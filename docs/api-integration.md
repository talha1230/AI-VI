# API Integration Guide: Platform APIs and External Services

## 🔌 Platform API Overview

This document provides comprehensive guidance for integrating with TikTok, YouTube, and other external APIs used in the AI video generation platform.

## 📱 TikTok API Integration

### Authentication & Setup

```mermaid
sequenceDiagram
    participant App as Application
    participant TikTok as TikTok API
    participant User as User
    
    User->>App: Initiate TikTok Authorization
    App->>TikTok: Redirect to Authorization URL
    TikTok->>User: Display Authorization Page
    User->>TikTok: Grant Permissions
    TikTok->>App: Authorization Code
    App->>TikTok: Exchange Code for Access Token
    TikTok->>App: Access Token + Refresh Token
    App->>App: Store Tokens Securely
```

### API Configuration

```python
# TikTok API Configuration
TIKTOK_CONFIG = {
    "client_id": "your_client_id",
    "client_secret": "your_client_secret",
    "redirect_uri": "https://yourapp.com/auth/tiktok/callback",
    "scope": "video.upload,user.info.basic",
    "api_base_url": "https://open-api.tiktok.com",
    "auth_url": "https://www.tiktok.com/auth/authorize/",
    "token_url": "https://open-api.tiktok.com/oauth/access_token/"
}

# Rate Limiting
TIKTOK_RATE_LIMITS = {
    "video_upload": {
        "requests_per_day": 100,
        "requests_per_hour": 10
    },
    "analytics": {
        "requests_per_hour": 1000
    }
}
```

### Video Upload Implementation

```python
# src/integrations/tiktok_api.py
import aiohttp
import asyncio
import json
import logging
from typing import Dict, Any, Optional
import hashlib
import time

class TikTokAPIClient:
    def __init__(self, config: Dict[str, str]):
        self.config = config
        self.base_url = config["api_base_url"]
        self.session = None
    
    async def __aenter__(self):
        self.session = aiohttp.ClientSession()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self.session:
            await self.session.close()
    
    async def upload_video(self, video_path: str, metadata: Dict[str, Any], access_token: str) -> Dict[str, Any]:
        """Upload video to TikTok using the Content Posting API"""
        try:
            # Step 1: Initialize upload session
            upload_init_response = await self._initialize_upload(metadata, access_token)
            
            if not upload_init_response.get("data"):
                raise TikTokAPIError("Failed to initialize upload session")
            
            upload_url = upload_init_response["data"]["upload_url"]
            publish_id = upload_init_response["data"]["publish_id"]
            
            # Step 2: Upload video file
            upload_response = await self._upload_video_file(upload_url, video_path)
            
            if upload_response.get("status_code") != 200:
                raise TikTokAPIError("Video file upload failed")
            
            # Step 3: Publish video
            publish_response = await self._publish_video(publish_id, access_token)
            
            return {
                "success": True,
                "publish_id": publish_id,
                "share_url": publish_response.get("data", {}).get("share_url"),
                "video_id": publish_response.get("data", {}).get("video_id")
            }
            
        except Exception as e:
            logging.error(f"TikTok video upload failed: {e}")
            raise TikTokAPIError(f"Upload failed: {str(e)}")
    
    async def _initialize_upload(self, metadata: Dict[str, Any], access_token: str) -> Dict[str, Any]:
        """Initialize TikTok video upload session"""
        url = f"{self.base_url}/v2/post/publish/inbox/video/init/"
        
        headers = {
            "Authorization": f"Bearer {access_token}",
            "Content-Type": "application/json; charset=UTF-8"
        }
        
        # Prepare post info according to TikTok API requirements
        post_info = {
            "title": metadata.get("title", "")[:300],  # Max 300 characters
            "description": metadata.get("description", "")[:2200],  # Max 2200 characters
            "privacy_level": metadata.get("privacy_level", "MUTUAL_FOLLOW_FRIEND"),
            "disable_duet": metadata.get("disable_duet", False),
            "disable_comment": metadata.get("disable_comment", False),
            "disable_stitch": metadata.get("disable_stitch", False),
            "video_cover_timestamp_ms": metadata.get("cover_timestamp", 1000)
        }
        
        # Add hashtags to description if provided
        if metadata.get("hashtags"):
            hashtags = " ".join([f"#{tag}" for tag in metadata["hashtags"][:20]])
            post_info["description"] += f" {hashtags}"
        
        data = {
            "post_info": post_info,
            "source_info": {
                "source": "FILE_UPLOAD",
                "video_size": self._get_file_size(metadata.get("video_path")),
                "chunk_size": 10000000,  # 10MB
                "total_chunk_count": 1
            }
        }
        
        async with self.session.post(url, headers=headers, json=data) as response:
            response_data = await response.json()
            
            if response.status == 200 and response_data.get("error", {}).get("code") == "ok":
                return response_data
            else:
                error_msg = response_data.get("error", {}).get("message", "Unknown error")
                raise TikTokAPIError(f"Upload initialization failed: {error_msg}")
    
    async def _upload_video_file(self, upload_url: str, video_path: str) -> Dict[str, Any]:
        """Upload video file to TikTok's storage"""
        headers = {
            "Content-Type": "video/mp4"
        }
        
        with open(video_path, 'rb') as video_file:
            video_data = video_file.read()
        
        async with self.session.put(upload_url, headers=headers, data=video_data) as response:
            return {
                "status_code": response.status,
                "response_headers": dict(response.headers)
            }
    
    async def _publish_video(self, publish_id: str, access_token: str) -> Dict[str, Any]:
        """Publish the uploaded video"""
        url = f"{self.base_url}/v2/post/publish/video/init/"
        
        headers = {
            "Authorization": f"Bearer {access_token}",
            "Content-Type": "application/json; charset=UTF-8"
        }
        
        data = {
            "post_id": publish_id
        }
        
        async with self.session.post(url, headers=headers, json=data) as response:
            response_data = await response.json()
            
            if response.status == 200:
                return response_data
            else:
                error_msg = response_data.get("error", {}).get("message", "Publish failed")
                raise TikTokAPIError(f"Video publish failed: {error_msg}")

# Error Classes
class TikTokAPIError(Exception):
    """TikTok API specific error"""
    pass

class TikTokRateLimitError(TikTokAPIError):
    """Rate limit exceeded error"""
    def __init__(self, retry_after: int = None):
        self.retry_after = retry_after
        super().__init__(f"Rate limit exceeded. Retry after: {retry_after} seconds")
```

## 🎥 YouTube Data API Integration

### Authentication Setup

```python
# YouTube API Configuration
YOUTUBE_CONFIG = {
    "client_id": "your_client_id.googleusercontent.com",
    "client_secret": "your_client_secret",
    "redirect_uri": "https://yourapp.com/auth/youtube/callback",
    "scope": "https://www.googleapis.com/auth/youtube.upload https://www.googleapis.com/auth/youtube.readonly",
    "api_service_name": "youtube",
    "api_version": "v3"
}
```

### YouTube Shorts Upload

```python
# src/integrations/youtube_api.py
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload
from googleapiclient.errors import HttpError
import asyncio
import logging
from typing import Dict, Any, Optional

class YouTubeAPIClient:
    def __init__(self, config: Dict[str, str]):
        self.config = config
        self.service = None
    
    def initialize_service(self, credentials: Credentials):
        """Initialize YouTube API service with credentials"""
        self.service = build(
            self.config["api_service_name"],
            self.config["api_version"],
            credentials=credentials
        )
    
    async def upload_video(self, video_path: str, metadata: Dict[str, Any]) -> Dict[str, Any]:
        """Upload video to YouTube as a Short"""
        try:
            # Prepare video metadata
            video_metadata = self._prepare_video_metadata(metadata)
            
            # Create media upload object
            media = MediaFileUpload(
                video_path,
                chunksize=-1,  # Upload entire file at once
                resumable=True,
                mimetype='video/mp4'
            )
            
            # Execute upload in thread pool to avoid blocking
            loop = asyncio.get_event_loop()
            response = await loop.run_in_executor(
                None,
                self._execute_upload,
                video_metadata,
                media
            )
            
            # Process response
            if response:
                video_id = response.get('id')
                return {
                    "success": True,
                    "video_id": video_id,
                    "video_url": f"https://www.youtube.com/watch?v={video_id}",
                    "shorts_url": f"https://www.youtube.com/shorts/{video_id}"
                }
            else:
                raise YouTubeAPIError("Upload failed - no response received")
                
        except HttpError as e:
            logging.error(f"YouTube API HTTP error: {e}")
            raise YouTubeAPIError(f"HTTP error: {e.error_details}")
        except Exception as e:
            logging.error(f"YouTube upload failed: {e}")
            raise YouTubeAPIError(f"Upload failed: {str(e)}")
    
    def _prepare_video_metadata(self, metadata: Dict[str, Any]) -> Dict[str, Any]:
        """Prepare video metadata for YouTube upload"""
        title = metadata.get("title", "")[:100]  # YouTube title limit
        description = metadata.get("description", "")
        
        # Ensure #Shorts hashtag is included
        if "#Shorts" not in description and "#shorts" not in description.lower():
            description += " #Shorts"
        
        # Add additional hashtags
        if metadata.get("hashtags"):
            hashtags = " ".join([f"#{tag}" for tag in metadata["hashtags"][:15]])
            description += f" {hashtags}"
        
        return {
            'snippet': {
                'title': title,
                'description': description[:5000],  # YouTube description limit
                'tags': metadata.get("tags", [])[:500],  # Tag character limit
                'categoryId': '22',  # People & Blogs category
                'defaultLanguage': 'en',
                'defaultAudioLanguage': 'en'
            },
            'status': {
                'privacyStatus': metadata.get("privacy_status", "public"),
                'selfDeclaredMadeForKids': False,
                'embeddable': True,
                'publicStatsViewable': True
            }
        }
    
    def _execute_upload(self, video_metadata: Dict[str, Any], media: MediaFileUpload) -> Dict[str, Any]:
        """Execute the video upload"""
        insert_request = self.service.videos().insert(
            part=','.join(video_metadata.keys()),
            body=video_metadata,
            media_body=media
        )
        
        response = None
        error = None
        retry = 0
        
        while response is None:
            try:
                status, response = insert_request.next_chunk()
                if status:
                    logging.info(f"YouTube upload progress: {int(status.progress() * 100)}%")
            except HttpError as e:
                if e.resp.status in [500, 502, 503, 504]:
                    # Retriable HTTP errors
                    error = f"A retriable HTTP error {e.resp.status} occurred:\n{e.content}"
                    retry += 1
                    if retry > 3:
                        raise
                    continue
                else:
                    raise
        
        return response

# Analytics Integration
class YouTubeAnalyticsClient:
    def __init__(self, config: Dict[str, str]):
        self.config = config
        self.service = None
    
    def initialize_service(self, credentials: Credentials):
        """Initialize YouTube Analytics API service"""
        self.service = build('youtubeAnalytics', 'v2', credentials=credentials)
    
    async def get_video_analytics(self, video_id: str, start_date: str, end_date: str) -> Dict[str, Any]:
        """Get analytics for a specific video"""
        try:
            loop = asyncio.get_event_loop()
            response = await loop.run_in_executor(
                None,
                self._fetch_analytics,
                video_id,
                start_date,
                end_date
            )
            
            return self._parse_analytics_response(response)
            
        except Exception as e:
            logging.error(f"YouTube analytics fetch failed: {e}")
            raise YouTubeAPIError(f"Analytics fetch failed: {str(e)}")
    
    def _fetch_analytics(self, video_id: str, start_date: str, end_date: str):
        """Fetch analytics data from YouTube Analytics API"""
        return self.service.reports().query(
            ids='channel==MINE',
            startDate=start_date,
            endDate=end_date,
            metrics='views,likes,dislikes,comments,shares,estimatedMinutesWatched,averageViewDuration',
            dimensions='video',
            filters=f'video=={video_id}'
        ).execute()
    
    def _parse_analytics_response(self, response: Dict[str, Any]) -> Dict[str, Any]:
        """Parse YouTube Analytics API response"""
        if not response.get('rows'):
            return {
                "views": 0,
                "likes": 0,
                "dislikes": 0,
                "comments": 0,
                "shares": 0,
                "watch_time_minutes": 0,
                "average_view_duration": 0
            }
        
        data = response['rows'][0]
        return {
            "views": data[1],
            "likes": data[2],
            "dislikes": data[3],
            "comments": data[4],
            "shares": data[5],
            "watch_time_minutes": data[6],
            "average_view_duration": data[7]
        }

class YouTubeAPIError(Exception):
    """YouTube API specific error"""
    pass
```

## 🤖 AI Service Integrations

### OpenAI API Integration

```python
# src/integrations/openai_client.py
import openai
import asyncio
import logging
from typing import Dict, Any, List, Optional
import json

class OpenAIClient:
    def __init__(self, api_key: str):
        self.client = openai.AsyncOpenAI(api_key=api_key)
        self.max_retries = 3
        self.retry_delay = 1
    
    async def generate_script(self, content: str, platform: str, style: str = "engaging") -> Dict[str, Any]:
        """Generate video script using GPT-4"""
        try:
            system_prompt = self._get_system_prompt(platform, style)
            user_prompt = self._build_user_prompt(content, platform)
            
            response = await self._make_request_with_retry(
                model="gpt-4",
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": user_prompt}
                ],
                max_tokens=1000,
                temperature=0.7
            )
            
            script_content = response.choices[0].message.content.strip()
            
            # Parse structured response
            try:
                parsed_script = json.loads(script_content)
                return parsed_script
            except json.JSONDecodeError:
                # Fallback to plain text
                return {
                    "script": script_content,
                    "title": self._extract_title(script_content),
                    "hashtags": self._extract_hashtags(script_content)
                }
                
        except Exception as e:
            logging.error(f"OpenAI script generation failed: {e}")
            raise OpenAIError(f"Script generation failed: {str(e)}")
    
    async def generate_image_prompts(self, script: str, num_scenes: int = 3) -> List[str]:
        """Generate DALL-E prompts for visual scenes"""
        try:
            system_prompt = """You are an expert at creating visual prompts for AI image generation. 
            Create detailed, specific prompts that will generate engaging visuals for short-form videos."""
            
            user_prompt = f"""Based on this video script, create {num_scenes} detailed image generation prompts:

Script: {script}

Requirements:
- Each prompt should be 1-2 sentences
- Focus on visual elements that support the script
- Use descriptive, specific language
- Consider lighting, composition, and style
- Make prompts suitable for DALL-E or Stable Diffusion

Return as JSON array: ["prompt1", "prompt2", "prompt3"]"""

            response = await self._make_request_with_retry(
                model="gpt-4",
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": user_prompt}
                ],
                max_tokens=500,
                temperature=0.8
            )
            
            prompts_json = response.choices[0].message.content.strip()
            return json.loads(prompts_json)
            
        except Exception as e:
            logging.error(f"Image prompt generation failed: {e}")
            raise OpenAIError(f"Image prompt generation failed: {str(e)}")
    
    async def _make_request_with_retry(self, **kwargs) -> Any:
        """Make OpenAI API request with retry logic"""
        for attempt in range(self.max_retries):
            try:
                response = await self.client.chat.completions.create(**kwargs)
                return response
                
            except openai.RateLimitError as e:
                if attempt < self.max_retries - 1:
                    wait_time = self.retry_delay * (2 ** attempt)
                    logging.warning(f"Rate limited, waiting {wait_time} seconds")
                    await asyncio.sleep(wait_time)
                    continue
                raise OpenAIError(f"Rate limit exceeded: {str(e)}")
                
            except openai.APIError as e:
                if attempt < self.max_retries - 1:
                    wait_time = self.retry_delay * (2 ** attempt)
                    logging.warning(f"API error, retrying in {wait_time} seconds: {e}")
                    await asyncio.sleep(wait_time)
                    continue
                raise OpenAIError(f"API error: {str(e)}")
                
            except Exception as e:
                logging.error(f"Unexpected error in OpenAI request: {e}")
                raise OpenAIError(f"Unexpected error: {str(e)}")
    
    def _get_system_prompt(self, platform: str, style: str) -> str:
        """Get platform and style-specific system prompt"""
        base_prompt = """You are an expert content creator specializing in viral short-form videos."""
        
        platform_prompts = {
            "tiktok": """Create engaging TikTok content that:
- Hooks viewers in the first 3 seconds
- Uses trending formats and current slang
- Includes popular hashtags
- Encourages engagement (likes, comments, shares)
- Fits TikTok's young, creative audience""",
            
            "youtube_shorts": """Create compelling YouTube Shorts content that:
- Delivers clear value or entertainment
- Has strong calls-to-action
- Uses SEO-friendly titles and descriptions
- Encourages subscriptions and engagement
- Appeals to YouTube's diverse audience"""
        }
        
        style_prompts = {
            "educational": "Focus on teaching something valuable in an easy-to-understand way",
            "entertaining": "Prioritize humor, fun, and keeping viewers engaged",
            "inspirational": "Create uplifting, motivational content that inspires action",
            "trending": "Use current trends, memes, and viral formats"
        }
        
        return f"{base_prompt}\n\n{platform_prompts.get(platform, '')}\n\n{style_prompts.get(style, '')}\n\nReturn response as JSON with: title, script, description, hashtags"

class OpenAIError(Exception):
    """OpenAI API specific error"""
    pass
```

### Azure Cognitive Services Integration

```python
# src/integrations/azure_speech.py
import azure.cognitiveservices.speech as speechsdk
import asyncio
import logging
import tempfile
import os
from typing import Dict, Any, Optional

class AzureSpeechClient:
    def __init__(self, subscription_key: str, region: str):
        self.speech_config = speechsdk.SpeechConfig(
            subscription=subscription_key,
            region=region
        )
        self.speech_config.set_speech_synthesis_output_format(
            speechsdk.SpeechSynthesisOutputFormat.Audio48Khz192KBitRateMonoMp3
        )
    
    async def text_to_speech(self, text: str, voice_settings: Dict[str, Any]) -> str:
        """Convert text to speech and return audio file path"""
        try:
            # Configure voice
            voice_name = voice_settings.get("voice_name", "en-US-AriaNeural")
            self.speech_config.speech_synthesis_voice_name = voice_name
            
            # Create SSML for better control
            ssml = self._create_ssml(text, voice_settings)
            
            # Create temporary file for output
            with tempfile.NamedTemporaryFile(suffix=".mp3", delete=False) as temp_file:
                temp_path = temp_file.name
            
            # Configure audio output
            audio_config = speechsdk.audio.AudioOutputConfig(filename=temp_path)
            
            # Create synthesizer
            synthesizer = speechsdk.SpeechSynthesizer(
                speech_config=self.speech_config,
                audio_config=audio_config
            )
            
            # Synthesize speech
            loop = asyncio.get_event_loop()
            result = await loop.run_in_executor(
                None,
                lambda: synthesizer.speak_ssml(ssml)
            )
            
            if result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
                logging.info(f"Speech synthesis completed: {temp_path}")
                return temp_path
            elif result.reason == speechsdk.ResultReason.Canceled:
                cancellation_details = result.cancellation_details
                error_msg = f"Speech synthesis canceled: {cancellation_details.reason}"
                if cancellation_details.error_details:
                    error_msg += f" Error: {cancellation_details.error_details}"
                raise AzureSpeechError(error_msg)
            else:
                raise AzureSpeechError(f"Speech synthesis failed: {result.reason}")
                
        except Exception as e:
            logging.error(f"Text-to-speech conversion failed: {e}")
            if os.path.exists(temp_path):
                os.unlink(temp_path)
            raise AzureSpeechError(f"TTS failed: {str(e)}")
    
    def _create_ssml(self, text: str, voice_settings: Dict[str, Any]) -> str:
        """Create SSML markup for enhanced speech synthesis"""
        voice_name = voice_settings.get("voice_name", "en-US-AriaNeural")
        rate = voice_settings.get("rate", "medium")
        pitch = voice_settings.get("pitch", "medium")
        style = voice_settings.get("style", "cheerful")
        
        # Clean text for SSML
        text = text.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
        
        ssml = f"""
        <speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis" 
               xmlns:mstts="https://www.w3.org/2001/mstts" xml:lang="en-US">
            <voice name="{voice_name}">
                <mstts:express-as style="{style}">
                    <prosody rate="{rate}" pitch="{pitch}">
                        {text}
                    </prosody>
                </mstts:express-as>
            </voice>
        </speak>
        """
        return ssml.strip()

class AzureSpeechError(Exception):
    """Azure Speech Services specific error"""
    pass
```

## 🔒 Authentication & Security

### OAuth 2.0 Flow Implementation

```python
# src/auth/oauth_manager.py
import asyncio
import aiohttp
import secrets
import hashlib
import base64
from urllib.parse import urlencode, parse_qs
from typing import Dict, Any, Optional
import logging

class OAuthManager:
    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self.state_storage = {}  # In production, use Redis or database
    
    def generate_authorization_url(self, platform: str, user_id: str) -> str:
        """Generate OAuth authorization URL"""
        platform_config = self.config[platform]
        
        # Generate state parameter for security
        state = secrets.token_urlsafe(32)
        self.state_storage[state] = {
            "platform": platform,
            "user_id": user_id,
            "timestamp": asyncio.get_event_loop().time()
        }
        
        # For PKCE (YouTube/Google)
        if platform == "youtube":
            code_verifier = base64.urlsafe_b64encode(secrets.token_bytes(32)).decode('utf-8').rstrip('=')
            code_challenge = base64.urlsafe_b64encode(
                hashlib.sha256(code_verifier.encode('utf-8')).digest()
            ).decode('utf-8').rstrip('=')
            
            self.state_storage[state]["code_verifier"] = code_verifier
            
            params = {
                "client_id": platform_config["client_id"],
                "redirect_uri": platform_config["redirect_uri"],
                "scope": platform_config["scope"],
                "response_type": "code",
                "state": state,
                "code_challenge": code_challenge,
                "code_challenge_method": "S256",
                "access_type": "offline",
                "prompt": "consent"
            }
        else:
            # Standard OAuth flow (TikTok)
            params = {
                "client_key": platform_config["client_id"],
                "redirect_uri": platform_config["redirect_uri"],
                "scope": platform_config["scope"],
                "response_type": "code",
                "state": state
            }
        
        auth_url = f"{platform_config['auth_url']}?{urlencode(params)}"
        return auth_url
    
    async def handle_callback(self, platform: str, code: str, state: str) -> Dict[str, Any]:
        """Handle OAuth callback and exchange code for tokens"""
        try:
            # Validate state
            if state not in self.state_storage:
                raise OAuthError("Invalid state parameter")
            
            state_data = self.state_storage.pop(state)
            
            # Check timestamp (state expires after 10 minutes)
            if asyncio.get_event_loop().time() - state_data["timestamp"] > 600:
                raise OAuthError("State parameter expired")
            
            # Exchange code for tokens
            tokens = await self._exchange_code_for_tokens(platform, code, state_data)
            
            return {
                "platform": platform,
                "user_id": state_data["user_id"],
                "tokens": tokens
            }
            
        except Exception as e:
            logging.error(f"OAuth callback handling failed: {e}")
            raise OAuthError(f"Callback handling failed: {str(e)}")
    
    async def _exchange_code_for_tokens(self, platform: str, code: str, state_data: Dict[str, Any]) -> Dict[str, Any]:
        """Exchange authorization code for access and refresh tokens"""
        platform_config = self.config[platform]
        
        if platform == "youtube":
            data = {
                "client_id": platform_config["client_id"],
                "client_secret": platform_config["client_secret"],
                "code": code,
                "grant_type": "authorization_code",
                "redirect_uri": platform_config["redirect_uri"],
                "code_verifier": state_data["code_verifier"]
            }
            token_url = "https://oauth2.googleapis.com/token"
            
        elif platform == "tiktok":
            data = {
                "client_key": platform_config["client_id"],
                "client_secret": platform_config["client_secret"],
                "code": code,
                "grant_type": "authorization_code",
                "redirect_uri": platform_config["redirect_uri"]
            }
            token_url = platform_config["token_url"]
        
        async with aiohttp.ClientSession() as session:
            async with session.post(token_url, data=data) as response:
                if response.status == 200:
                    tokens = await response.json()
                    return tokens
                else:
                    error_text = await response.text()
                    raise OAuthError(f"Token exchange failed: {error_text}")

class OAuthError(Exception):
    """OAuth specific error"""
    pass
```

## 📊 Rate Limiting & Error Handling

### Rate Limiting Implementation

```python
# src/utils/rate_limiter.py
import asyncio
import time
from typing import Dict, Any, Optional
import redis.asyncio as redis
import json
import logging

class RateLimiter:
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.limits = {
            "tiktok_upload": {"requests": 10, "window": 3600},  # 10 per hour
            "youtube_upload": {"requests": 100, "window": 86400},  # 100 per day
            "openai_gpt4": {"requests": 500, "window": 3600},  # 500 per hour
            "azure_speech": {"requests": 1000, "window": 3600}  # 1000 per hour
        }
    
    async def check_rate_limit(self, user_id: str, endpoint: str) -> Dict[str, Any]:
        """Check if user has exceeded rate limit for endpoint"""
        if endpoint not in self.limits:
            return {"allowed": True, "remaining": float('inf')}
        
        limit_config = self.limits[endpoint]
        key = f"rate_limit:{user_id}:{endpoint}"
        window = limit_config["window"]
        max_requests = limit_config["requests"]
        
        current_time = int(time.time())
        window_start = current_time - window
        
        # Use Redis sorted set for sliding window
        pipe = self.redis.pipeline()
        
        # Remove old entries
        pipe.zremrangebyscore(key, 0, window_start)
        
        # Count current requests
        pipe.zcard(key)
        
        # Add current request
        pipe.zadd(key, {str(current_time): current_time})
        
        # Set expiration
        pipe.expire(key, window)
        
        results = await pipe.execute()
        current_count = results[1]
        
        remaining = max(0, max_requests - current_count)
        allowed = current_count < max_requests
        
        if not allowed:
            # Calculate reset time
            oldest_entry = await self.redis.zrange(key, 0, 0, withscores=True)
            if oldest_entry:
                reset_time = int(oldest_entry[0][1]) + window
            else:
                reset_time = current_time + window
        else:
            reset_time = None
        
        return {
            "allowed": allowed,
            "remaining": remaining,
            "reset_time": reset_time,
            "limit": max_requests,
            "window": window
        }
    
    async def wait_for_rate_limit(self, user_id: str, endpoint: str) -> None:
        """Wait until rate limit allows request"""
        while True:
            rate_limit_status = await self.check_rate_limit(user_id, endpoint)
            
            if rate_limit_status["allowed"]:
                break
            
            if rate_limit_status["reset_time"]:
                wait_time = rate_limit_status["reset_time"] - int(time.time())
                if wait_time > 0:
                    logging.info(f"Rate limited for {endpoint}, waiting {wait_time} seconds")
                    await asyncio.sleep(min(wait_time, 60))  # Max 1 minute wait
```

This comprehensive API integration guide provides all the necessary components for integrating with TikTok, YouTube, and AI services while maintaining security, rate limiting, and proper error handling.
