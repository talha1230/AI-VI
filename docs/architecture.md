# System Architecture: AI-Powered Video Generation Platform

## 🏗️ Architecture Overview

The system follows a microservices architecture pattern deployed on Azure cloud infrastructure, designed for scalability, reliability, and efficient processing of AI-powered video generation workflows.

```mermaid
graph TB
    subgraph "External APIs"
        EXT1[OpenAI GPT-4]
        EXT2[Azure Cognitive Services]
        EXT3[TikTok API]
        EXT4[YouTube API]
        EXT5[Stability AI / DALL-E]
    end
    
    subgraph "API Gateway Layer"
        GW[Azure API Management]
        AUTH[Authentication Service]
    end
    
    subgraph "Application Layer"
        API[FastAPI Application]
        SCRIPT[Script Generator]
        VISUAL[Visual Creator]
        AUDIO[Audio Processor]
        ASSEMBLY[Video Assembler]
        UPLOAD[Upload Manager]
        ANALYTICS[Analytics Engine]
    end
    
    subgraph "Processing Layer"
        QUEUE[Azure Service Bus]
        WORKER1[Celery Workers]
        WORKER2[Background Tasks]
    end
    
    subgraph "Data Layer"
        DB[(Azure Cosmos DB)]
        CACHE[(Redis Cache)]
        BLOB[Azure Blob Storage]
        SEARCH[Azure AI Search]
    end
    
    subgraph "Monitoring & DevOps"
        MONITOR[Application Insights]
        LOG[Azure Monitor Logs]
        CICD[Azure DevOps]
    end
    
    %% Connections
    GW --> API
    AUTH --> API
    
    API --> SCRIPT
    API --> VISUAL
    API --> AUDIO
    API --> ASSEMBLY
    API --> UPLOAD
    API --> ANALYTICS
    
    SCRIPT --> EXT1
    VISUAL --> EXT5
    AUDIO --> EXT2
    UPLOAD --> EXT3
    UPLOAD --> EXT4
    
    SCRIPT --> QUEUE
    VISUAL --> QUEUE
    AUDIO --> QUEUE
    ASSEMBLY --> QUEUE
    
    QUEUE --> WORKER1
    QUEUE --> WORKER2
    
    WORKER1 --> DB
    WORKER1 --> CACHE
    WORKER1 --> BLOB
    
    API --> CACHE
    API --> DB
    
    API --> MONITOR
    WORKER1 --> LOG
```

## 🔄 Video Generation Flow

```mermaid
sequenceDiagram
    participant User
    participant API as FastAPI Gateway
    participant Queue as Service Bus
    participant Script as Script Generator
    participant Visual as Visual Creator
    participant Audio as Audio Processor
    participant Assembly as Video Assembler
    participant Upload as Upload Manager
    participant Storage as Blob Storage
    participant Platform as TikTok/YouTube
    
    User->>API: Submit content request
    API->>Queue: Queue script generation
    Queue->>Script: Process script generation
    Script->>Queue: Script ready
    
    Queue->>Visual: Generate visuals
    Queue->>Audio: Process audio
    
    par Visual Generation
        Visual->>Storage: Store generated images
    and Audio Generation
        Audio->>Storage: Store audio files
    end
    
    Queue->>Assembly: Assemble video
    Assembly->>Storage: Fetch visuals & audio
    Assembly->>Storage: Store final video
    
    Queue->>Upload: Upload to platforms
    Upload->>Platform: Upload video
    Platform->>Upload: Upload confirmation
    
    Upload->>API: Process complete
    API->>User: Video published
```

## 🧩 Microservices Architecture

### 1. API Gateway Service

```python
# FastAPI Gateway Configuration
from fastapi import FastAPI, Depends, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.security import HTTPBearer
import asyncio
from typing import List, Dict, Any

app = FastAPI(title="AI Video Generation API", version="1.0.0")

# Middleware configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Security
security = HTTPBearer()

@app.post("/api/v1/generate-video")
async def generate_video(request: VideoRequest, token=Depends(security)):
    """Main endpoint for video generation"""
    try:
        # Validate request
        await validate_request(request)
        
        # Queue processing
        job_id = await queue_video_generation(request)
        
        return {"job_id": job_id, "status": "queued"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### 2. Script Generation Service

```mermaid
graph LR
    A[Content Input] --> B[Content Analysis]
    B --> C[Script Template Selection]
    C --> D[GPT-4 Generation]
    D --> E[Script Optimization]
    E --> F[Quality Validation]
    F --> G[Script Output]
    
    style A fill:#e1f5fe
    style G fill:#e8f5e8
```

**Key Components:**

- **Content Analyzer**: Extracts key themes and topics
- **Template Engine**: Selects appropriate script templates
- **AI Generator**: Uses GPT-4 for script creation
- **Optimizer**: Optimizes for platform-specific requirements
- **Validator**: Ensures content policy compliance

### 3. Visual Content Creator

```mermaid
graph TD
    A[Script Input] --> B[Scene Analysis]
    B --> C[Visual Style Selection]
    C --> D{Visual Type}
    
    D -->|Static Images| E[DALL-E/Stability AI]
    D -->|Video Clips| F[Stock Video API]
    D -->|Generated Video| G[RunwayML/Luma AI]
    
    E --> H[Image Processing]
    F --> I[Video Processing]
    G --> I
    
    H --> J[Visual Validation]
    I --> J
    J --> K[Asset Storage]
```

### 4. Audio Processing Service

```python
# Audio Processing Pipeline
import azure.cognitiveservices.speech as speechsdk
from pydub import AudioSegment
import numpy as np

class AudioProcessor:
    def __init__(self):
        self.speech_config = speechsdk.SpeechConfig(
            subscription=os.getenv("AZURE_SPEECH_KEY"),
            region=os.getenv("AZURE_SPEECH_REGION")
        )
    
    async def generate_voiceover(self, script: str, voice_settings: dict) -> str:
        """Generate voiceover from script"""
        synthesizer = speechsdk.SpeechSynthesizer(
            speech_config=self.speech_config
        )
        
        # Generate speech
        result = synthesizer.speak_text_async(script).get()
        
        # Process audio
        audio_path = await self.process_audio(result.audio_data, voice_settings)
        return audio_path
    
    async def add_background_music(self, voiceover_path: str, music_style: str) -> str:
        """Add background music to voiceover"""
        # Load voiceover
        voiceover = AudioSegment.from_wav(voiceover_path)
        
        # Select and load background music
        background_music = await self.select_background_music(music_style)
        background = AudioSegment.from_mp3(background_music)
        
        # Mix audio
        mixed_audio = voiceover.overlay(background - 20)  # Lower background volume
        
        # Export result
        output_path = f"/tmp/mixed_audio_{uuid.uuid4()}.wav"
        mixed_audio.export(output_path, format="wav")
        
        return output_path
```

### 5. Video Assembly Engine

```python
# Video Assembly Service
from moviepy.editor import *
import cv2
import numpy as np

class VideoAssembler:
    def __init__(self):
        self.output_settings = {
            "tiktok": {"resolution": (1080, 1920), "fps": 30, "duration": 60},
            "youtube_shorts": {"resolution": (1080, 1920), "fps": 30, "duration": 60}
        }
    
    async def assemble_video(self, assets: dict, platform: str) -> str:
        """Assemble final video from components"""
        settings = self.output_settings[platform]
        
        # Load components
        visuals = await self.load_visuals(assets['visuals'])
        audio = AudioFileClip(assets['audio'])
        
        # Create video composition
        video_clips = []
        
        for i, visual in enumerate(visuals):
            if visual['type'] == 'image':
                # Convert image to video clip
                clip = ImageClip(visual['path']).set_duration(visual['duration'])
                clip = clip.resize(settings['resolution'])
            else:
                # Process video clip
                clip = VideoFileClip(visual['path'])
                clip = clip.resize(settings['resolution'])
            
            # Add transitions
            if i > 0:
                clip = clip.crossfadein(0.5)
            
            video_clips.append(clip)
        
        # Concatenate clips
        final_video = concatenate_videoclips(video_clips)
        
        # Add audio
        final_video = final_video.set_audio(audio)
        
        # Add captions if needed
        if assets.get('captions'):
            final_video = await self.add_captions(final_video, assets['captions'])
        
        # Export video
        output_path = f"/tmp/final_video_{uuid.uuid4()}.mp4"
        final_video.write_videofile(
            output_path,
            fps=settings['fps'],
            codec='libx264',
            audio_codec='aac'
        )
        
        return output_path
```

## 📊 Data Architecture

```mermaid
erDiagram
    USER ||--o{ VIDEO_REQUEST : creates
    VIDEO_REQUEST ||--o{ PROCESSING_JOB : generates
    PROCESSING_JOB ||--o{ SCRIPT : creates
    PROCESSING_JOB ||--o{ VISUAL_ASSET : creates
    PROCESSING_JOB ||--o{ AUDIO_ASSET : creates
    PROCESSING_JOB ||--|| FINAL_VIDEO : produces
    FINAL_VIDEO ||--o{ UPLOAD_JOB : triggers
    UPLOAD_JOB ||--o{ PLATFORM_POST : creates
    PLATFORM_POST ||--o{ ANALYTICS_DATA : generates
    
    USER {
        string user_id PK
        string email
        string subscription_tier
        datetime created_at
        datetime last_active
    }
    
    VIDEO_REQUEST {
        string request_id PK
        string user_id FK
        json content_data
        string target_platforms
        json preferences
        string status
        datetime created_at
    }
    
    PROCESSING_JOB {
        string job_id PK
        string request_id FK
        string job_type
        json parameters
        string status
        json result_data
        datetime started_at
        datetime completed_at
    }
    
    SCRIPT {
        string script_id PK
        string job_id FK
        text content
        json metadata
        float quality_score
        datetime generated_at
    }
    
    VISUAL_ASSET {
        string asset_id PK
        string job_id FK
        string asset_type
        string storage_path
        json metadata
        datetime created_at
    }
    
    FINAL_VIDEO {
        string video_id PK
        string job_id FK
        string storage_path
        json metadata
        int duration_seconds
        string resolution
        datetime created_at
    }
    
    PLATFORM_POST {
        string post_id PK
        string video_id FK
        string platform
        string platform_post_id
        string status
        datetime posted_at
    }
    
    ANALYTICS_DATA {
        string analytics_id PK
        string post_id FK
        int views
        int likes
        int shares
        int comments
        float engagement_rate
        datetime recorded_at
    }
```

## 🔄 Message Queue Architecture

```mermaid
graph TB
    subgraph "Service Bus Topics"
        T1[video-generation-topic]
        T2[content-processing-topic]
        T3[upload-management-topic]
        T4[analytics-topic]
    end
    
    subgraph "Subscriptions"
        S1[script-generator-sub]
        S2[visual-creator-sub]
        S3[audio-processor-sub]
        S4[video-assembler-sub]
        S5[upload-manager-sub]
        S6[analytics-collector-sub]
    end
    
    subgraph "Dead Letter Queues"
        DLQ1[failed-script-generation]
        DLQ2[failed-visual-creation]
        DLQ3[failed-uploads]
    end
    
    T1 --> S1
    T2 --> S2
    T2 --> S3
    T2 --> S4
    T3 --> S5
    T4 --> S6
    
    S1 -.-> DLQ1
    S2 -.-> DLQ2
    S5 -.-> DLQ3
```

### Message Schemas

```python
# Message Schema Definitions
from pydantic import BaseModel
from typing import Dict, List, Optional
from datetime import datetime

class VideoGenerationMessage(BaseModel):
    request_id: str
    user_id: str
    content: Dict
    platforms: List[str]
    preferences: Dict
    priority: int = 0
    created_at: datetime

class ProcessingCompleteMessage(BaseModel):
    job_id: str
    request_id: str
    job_type: str
    status: str
    result_data: Optional[Dict] = None
    error_message: Optional[str] = None
    processing_time: int
    completed_at: datetime

class UploadMessage(BaseModel):
    video_id: str
    platform: str
    metadata: Dict
    retry_count: int = 0
    scheduled_time: Optional[datetime] = None
```

## 🛡️ Security Architecture

```mermaid
graph TB
    subgraph "External Access"
        WEB[Web Client]
        API_CLIENT[API Client]
        WEBHOOK[Platform Webhooks]
    end
    
    subgraph "Security Layer"
        WAF[Web Application Firewall]
        APIM[API Management]
        AUTH[Azure AD B2C]
        RBAC[Role-Based Access Control]
    end
    
    subgraph "Application Security"
        JWT[JWT Validation]
        RATE[Rate Limiting]
        ENCRYPT[Data Encryption]
        SECRETS[Key Vault]
    end
    
    subgraph "Network Security"
        VNET[Virtual Network]
        NSG[Network Security Groups]
        PRIVATE[Private Endpoints]
    end
    
    WEB --> WAF
    API_CLIENT --> WAF
    WEBHOOK --> WAF
    
    WAF --> APIM
    APIM --> AUTH
    AUTH --> RBAC
    
    RBAC --> JWT
    JWT --> RATE
    RATE --> ENCRYPT
    ENCRYPT --> SECRETS
    
    SECRETS --> VNET
    VNET --> NSG
    NSG --> PRIVATE
```

## 📈 Scalability Patterns

### Horizontal Scaling Strategy

```mermaid
graph TB
    subgraph "Load Balancer"
        LB[Azure Load Balancer]
    end
    
    subgraph "API Tier - Auto Scale"
        API1[FastAPI Instance 1]
        API2[FastAPI Instance 2]
        API3[FastAPI Instance N]
    end
    
    subgraph "Processing Tier - Scale Sets"
        PS1[Processing Node 1]
        PS2[Processing Node 2]
        PS3[Processing Node N]
    end
    
    subgraph "Data Tier - Managed Services"
        COSMOS[Cosmos DB Auto Scale]
        REDIS[Redis Premium Cluster]
        BLOB[Blob Storage]
    end
    
    LB --> API1
    LB --> API2
    LB --> API3
    
    API1 --> PS1
    API2 --> PS2
    API3 --> PS3
    
    PS1 --> COSMOS
    PS2 --> REDIS
    PS3 --> BLOB
```

### Auto-Scaling Configuration

```yaml
# Azure Container Instances Auto-Scaling
apiVersion: apps/v1
kind: Deployment
metadata:
  name: video-processor
spec:
  replicas: 3
  selector:
    matchLabels:
      app: video-processor
  template:
    metadata:
      labels:
        app: video-processor
    spec:
      containers:
      - name: processor
        image: aireels/video-processor:latest
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: video-processor-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: video-processor
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

## 🔍 Monitoring & Observability

```mermaid
graph TB
    subgraph "Application Metrics"
        APP_METRICS[Custom Metrics]
        PERF[Performance Counters]
        LOGS[Application Logs]
    end
    
    subgraph "Infrastructure Metrics"
        INFRA[Azure Monitor]
        CONTAINER[Container Insights]
        NETWORK[Network Monitoring]
    end
    
    subgraph "Business Metrics"
        VIDEO_COUNT[Videos Generated]
        UPLOAD_SUCCESS[Upload Success Rate]
        ENGAGEMENT[Engagement Metrics]
    end
    
    subgraph "Alerting & Dashboards"
        ALERTS[Azure Alerts]
        DASHBOARD[Grafana Dashboards]
        REPORTS[Automated Reports]
    end
    
    APP_METRICS --> ALERTS
    INFRA --> ALERTS
    BUSINESS_METRICS --> DASHBOARD
    
    ALERTS --> DASHBOARD
    DASHBOARD --> REPORTS
```

## 💾 Disaster Recovery

```mermaid
graph LR
    subgraph "Primary Region (East US)"
        PR_API[API Services]
        PR_DB[Primary Database]
        PR_STORAGE[Primary Storage]
    end
    
    subgraph "Secondary Region (West US)"
        SR_API[Standby API Services]
        SR_DB[Replica Database]
        SR_STORAGE[Geo-Replicated Storage]
    end
    
    subgraph "Recovery Components"
        TRAFFIC_MANAGER[Azure Traffic Manager]
        BACKUP[Automated Backups]
        FAILOVER[Failover Procedures]
    end
    
    PR_API -.->|Geo-Replication| SR_API
    PR_DB -.->|Continuous Replication| SR_DB
    PR_STORAGE -.->|Geo-Replication| SR_STORAGE
    
    TRAFFIC_MANAGER --> PR_API
    TRAFFIC_MANAGER -.->|Failover| SR_API
    
    BACKUP --> FAILOVER
```

## 🔧 Deployment Architecture

```mermaid
graph TB
    subgraph "Development"
        DEV_CODE[Source Code]
        DEV_BUILD[Build & Test]
        DEV_DEPLOY[Dev Deployment]
    end
    
    subgraph "Staging"
        STAGE_DEPLOY[Staging Deployment]
        STAGE_TEST[Integration Tests]
        STAGE_APPROVE[Manual Approval]
    end
    
    subgraph "Production"
        PROD_BLUE[Blue Environment]
        PROD_GREEN[Green Environment]
        PROD_SWITCH[Traffic Switch]
    end
    
    DEV_CODE --> DEV_BUILD
    DEV_BUILD --> DEV_DEPLOY
    DEV_DEPLOY --> STAGE_DEPLOY
    
    STAGE_DEPLOY --> STAGE_TEST
    STAGE_TEST --> STAGE_APPROVE
    STAGE_APPROVE --> PROD_BLUE
    
    PROD_BLUE -.->|Blue/Green Deployment| PROD_GREEN
    PROD_GREEN --> PROD_SWITCH
```

This comprehensive architecture provides a robust, scalable foundation for the AI-powered video generation platform, ensuring high availability, performance, and maintainability across all components.
