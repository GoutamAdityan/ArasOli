# Design Document: GovSpeak

## Overview

GovSpeak is a voice-first AI platform that bridges the digital divide by transforming government notices into interactive audio experiences for rural communities. The system employs a multimodal AI pipeline combining computer vision (OCR), natural language processing (Q&A), speech synthesis (TTS), and speech recognition (STT) to create a seamless voice-based information access system.

The architecture follows a serverless, offline-first approach with three distinct phases:
1. **Notice Upload & Broadcast**: Image → Text → Audio pipeline with offline caching
2. **Interactive Q&A**: Voice → Text → RAG-based Answer → Audio response loop
3. **Sentiment & Analytics**: Feedback collection and aggregation for insights

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer - PWA"
        UI[React UI]
        SW[Service Worker]
        Cache[IndexedDB Cache]
        Audio[Audio Player]
        Mic[Voice Input]
    end
    
    subgraph "API Layer - Vercel Serverless"
        Upload[/upload-notice]
        Generate[/generate-audio]
        Question[/process-question]
        Answer[/generate-answer]
        Poll[/submit-poll]
        Analytics[/get-analytics]
    end
    
    subgraph "AI Services"
        Gemini[Gemini Flash<br/>OCR + Language + Q&A]
        TTS[HuggingFace MMS<br/>1100+ Dialects]
        STT[OpenAI Whisper<br/>Speech-to-Text]
    end
    
    subgraph "Data Layer - Supabase"
        DB[(PostgreSQL)]
        Storage[Object Storage]
    end
    
    UI --> Upload
    Upload --> Gemini
    Gemini --> Generate
    Generate --> TTS
    TTS --> Storage
    Storage --> SW
    SW --> Cache
    Cache --> Audio
    
    Mic --> Question
    Question --> STT
    STT --> Answer
    Answer --> Gemini
    Answer --> DB
    Gemini --> TTS
    
    UI --> Poll
    Poll --> DB
    UI --> Analytics
    Analytics --> DB
```

### System Components

**Frontend (React 18 + Vite PWA)**
- Single Page Application with offline-first architecture
- Service Worker with Workbox for intelligent caching
- IndexedDB for structured data storage
- Web Audio API for playback control

**Backend (Vercel Serverless Functions)**
- Stateless API routes with automatic scaling
- Edge functions for low-latency responses
- Environment-based configuration for API keys

**AI Services Integration**
- Gemini Flash: Vision API for OCR, Text API for language detection and Q&A reasoning
- HuggingFace MMS: Inference API for multilingual TTS
- OpenAI Whisper: API for speech-to-text conversion

**Database (Supabase)**
- PostgreSQL for relational data (notices, Q&A logs, sentiment)
- Row-level security for access control
- Real-time subscriptions for analytics updates
- Object storage for audio files and images

### Caching Strategy

**Service Worker Cache Policies:**
- **Audio files**: Cache-first with background update (stale-while-revalidate)
- **API responses**: Network-first with cache fallback
- **Static assets**: Cache-first with versioning
- **Images**: Cache-first with size limits

**Cache Invalidation:**
- LRU eviction when cache exceeds 100MB
- Version-based invalidation for static assets
- TTL-based expiration for API responses (24 hours)

## Components and Interfaces

### 1. Notice Upload Component

**Responsibilities:**
- Accept image uploads from community leaders
- Validate file format and size
- Display upload progress and status

**Interface:**
```typescript
interface NoticeUploadComponent {
  // Accepts image file and returns upload status
  uploadNotice(file: File): Promise<UploadResult>
  
  // Validates file before upload
  validateFile(file: File): ValidationResult
}

interface UploadResult {
  noticeId: string
  status: 'processing' | 'completed' | 'failed'
  extractedText?: string
  detectedLanguage?: string
  error?: string
}

interface ValidationResult {
  valid: boolean
  error?: string
}
```

### 2. OCR Service

**Responsibilities:**
- Extract text from uploaded images using Gemini Flash Vision API
- Handle various image qualities and formats
- Return structured text with confidence scores

**Interface:**
```typescript
interface OCRService {
  // Extracts text from image buffer
  extractText(imageBuffer: Buffer): Promise<OCRResult>
}

interface OCRResult {
  text: string
  confidence: number
  language?: string
  error?: string
}
```

### 3. Language Detector

**Responsibilities:**
- Identify source language from extracted text
- Detect primary language when multiple languages present
- Map language to available TTS dialects

**Interface:**
```typescript
interface LanguageDetector {
  // Detects language from text
  detectLanguage(text: string): Promise<LanguageResult>
  
  // Maps detected language to TTS dialect code
  mapToDialect(language: string): string
}

interface LanguageResult {
  primaryLanguage: string
  confidence: number
  dialectCode: string
  alternativeLanguages?: Array<{language: string, confidence: number}>
}
```

### 4. TTS Engine

**Responsibilities:**
- Generate audio from text using HuggingFace MMS
- Support 1,100+ language dialects
- Optimize audio format for bandwidth

**Interface:**
```typescript
interface TTSEngine {
  // Generates audio from text in specified dialect
  generateAudio(text: string, dialectCode: string): Promise<AudioResult>
  
  // Lists available dialects
  getSupportedDialects(): Promise<string[]>
}

interface AudioResult {
  audioUrl: string
  format: 'mp3' | 'opus'
  duration: number
  size: number
  error?: string
}
```

### 5. Audio Player Component

**Responsibilities:**
- Play audio with controls (play, pause, seek, speed)
- Display playback progress
- Handle offline playback from cache

**Interface:**
```typescript
interface AudioPlayerComponent {
  // Loads and plays audio from URL or cache
  play(audioUrl: string): Promise<void>
  
  // Pauses playback
  pause(): void
  
  // Seeks to specific time
  seek(timeSeconds: number): void
  
  // Adjusts playback speed
  setSpeed(speed: number): void
  
  // Returns current playback state
  getState(): PlaybackState
}

interface PlaybackState {
  isPlaying: boolean
  currentTime: number
  duration: number
  speed: number
  buffered: number
}
```

### 6. Voice Input Handler

**Responsibilities:**
- Capture voice input from microphone
- Provide visual feedback during recording
- Handle recording errors and permissions

**Interface:**
```typescript
interface VoiceInputHandler {
  // Starts recording voice input
  startRecording(): Promise<void>
  
  // Stops recording and returns audio blob
  stopRecording(): Promise<Blob>
  
  // Checks microphone permissions
  checkPermissions(): Promise<boolean>
  
  // Returns recording state
  getState(): RecordingState
}

interface RecordingState {
  isRecording: boolean
  duration: number
  hasPermission: boolean
}
```

### 7. STT Service

**Responsibilities:**
- Convert speech audio to text using Whisper
- Handle multiple languages
- Provide transcription confidence scores

**Interface:**
```typescript
interface STTService {
  // Transcribes audio blob to text
  transcribe(audioBlob: Blob, language?: string): Promise<TranscriptionResult>
}

interface TranscriptionResult {
  text: string
  confidence: number
  language: string
  error?: string
}
```

### 8. RAG System

**Responsibilities:**
- Retrieve relevant notice content based on question
- Use semantic similarity for matching
- Return ranked relevant passages

**Interface:**
```typescript
interface RAGSystem {
  // Indexes notice content for retrieval
  indexNotice(noticeId: string, content: string): Promise<void>
  
  // Retrieves relevant content for question
  retrieve(question: string, noticeId: string, topK: number): Promise<RetrievalResult>
}

interface RetrievalResult {
  passages: Array<{
    text: string
    score: number
    startIndex: number
    endIndex: number
  }>
}
```

### 9. Q&A Engine

**Responsibilities:**
- Generate contextual answers using Gemini + RAG
- Ensure answers are grounded in notice content
- Handle unanswerable questions gracefully

**Interface:**
```typescript
interface QAEngine {
  // Generates answer from question and context
  generateAnswer(question: string, context: string, noticeId: string): Promise<AnswerResult>
}

interface AnswerResult {
  answer: string
  confidence: number
  isGrounded: boolean
  sources?: string[]
  error?: string
}
```

### 10. Sentiment Analyzer

**Responsibilities:**
- Classify user responses as positive, neutral, or negative
- Extract emotion indicators from text
- Aggregate sentiment across users

**Interface:**
```typescript
interface SentimentAnalyzer {
  // Analyzes sentiment from text response
  analyzeSentiment(text: string): Promise<SentimentResult>
  
  // Aggregates sentiment for a notice
  aggregateSentiment(noticeId: string): Promise<AggregatedSentiment>
}

interface SentimentResult {
  sentiment: 'positive' | 'neutral' | 'negative'
  confidence: number
  emotions: Array<{emotion: string, score: number}>
}

interface AggregatedSentiment {
  positive: number
  neutral: number
  negative: number
  totalResponses: number
}
```

### 11. Analytics Dashboard Component

**Responsibilities:**
- Display comprehension metrics
- Show top questions and confusion topics
- Provide filtering and date range selection

**Interface:**
```typescript
interface AnalyticsDashboardComponent {
  // Fetches analytics for date range
  getAnalytics(startDate: Date, endDate: Date, noticeId?: string): Promise<AnalyticsData>
  
  // Exports analytics data
  exportData(format: 'csv' | 'json'): Promise<Blob>
}

interface AnalyticsData {
  comprehensionRate: number
  topQuestions: Array<{question: string, count: number}>
  confusionTopics: Array<{topic: string, comprehensionRate: number}>
  engagement: {
    totalPlays: number
    uniqueUsers: number
    avgQASessionsPerUser: number
  }
  sentiment: AggregatedSentiment
}
```

### 12. Cache Manager

**Responsibilities:**
- Manage service worker cache storage
- Implement LRU eviction policy
- Sync cached data when online

**Interface:**
```typescript
interface CacheManager {
  // Caches audio file
  cacheAudio(url: string, audioBlob: Blob): Promise<void>
  
  // Retrieves cached audio
  getCachedAudio(url: string): Promise<Blob | null>
  
  // Evicts least recently used items
  evictLRU(targetSize: number): Promise<void>
  
  // Syncs cache with server
  sync(): Promise<void>
  
  // Returns cache statistics
  getStats(): Promise<CacheStats>
}

interface CacheStats {
  totalSize: number
  itemCount: number
  hitRate: number
  lastSync: Date
}
```

## Data Models

### Database Schema

**notices table:**
```sql
CREATE TABLE notices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  uploaded_by UUID REFERENCES auth.users(id),
  image_url TEXT NOT NULL,
  extracted_text TEXT NOT NULL,
  detected_language VARCHAR(10) NOT NULL,
  dialect_code VARCHAR(20) NOT NULL,
  audio_url TEXT,
  audio_duration INTEGER,
  status VARCHAR(20) NOT NULL,
  approved BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_notices_status ON notices(status);
CREATE INDEX idx_notices_created_at ON notices(created_at DESC);
```

**qa_logs table:**
```sql
CREATE TABLE qa_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  notice_id UUID REFERENCES notices(id) ON DELETE CASCADE,
  session_id VARCHAR(100) NOT NULL,
  question_text TEXT NOT NULL,
  answer_text TEXT NOT NULL,
  confidence DECIMAL(3,2),
  is_grounded BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_qa_logs_notice_id ON qa_logs(notice_id);
CREATE INDEX idx_qa_logs_created_at ON qa_logs(created_at DESC);
CREATE INDEX idx_qa_logs_session_id ON qa_logs(session_id);
```

**sentiment_polls table:**
```sql
CREATE TABLE sentiment_polls (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  notice_id UUID REFERENCES notices(id) ON DELETE CASCADE,
  session_id VARCHAR(100) NOT NULL,
  sentiment VARCHAR(20) NOT NULL,
  confidence DECIMAL(3,2),
  emotions JSONB,
  response_text TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_sentiment_polls_notice_id ON sentiment_polls(notice_id);
CREATE INDEX idx_sentiment_polls_sentiment ON sentiment_polls(sentiment);
```

**cache_metadata table (for sync tracking):**
```sql
CREATE TABLE cache_metadata (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  resource_url TEXT UNIQUE NOT NULL,
  resource_type VARCHAR(20) NOT NULL,
  size INTEGER NOT NULL,
  last_accessed TIMESTAMP DEFAULT NOW(),
  version INTEGER DEFAULT 1
);

CREATE INDEX idx_cache_metadata_last_accessed ON cache_metadata(last_accessed);
```

### TypeScript Data Models

```typescript
interface Notice {
  id: string
  uploadedBy: string
  imageUrl: string
  extractedText: string
  detectedLanguage: string
  dialectCode: string
  audioUrl?: string
  audioDuration?: number
  status: 'processing' | 'completed' | 'failed'
  approved: boolean
  createdAt: Date
  updatedAt: Date
}

interface QALog {
  id: string
  noticeId: string
  sessionId: string
  questionText: string
  answerText: string
  confidence: number
  isGrounded: boolean
  createdAt: Date
}

interface SentimentPoll {
  id: string
  noticeId: string
  sessionId: string
  sentiment: 'positive' | 'neutral' | 'negative'
  confidence: number
  emotions: Array<{emotion: string, score: number}>
  responseText?: string
  createdAt: Date
}

interface CacheMetadata {
  id: string
  resourceUrl: string
  resourceType: 'audio' | 'image' | 'api'
  size: number
  lastAccessed: Date
  version: number
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: File Upload Validation

*For any* uploaded file, the system should accept it if and only if it is in JPEG, PNG, or WebP format and is under 10MB in size.

**Validates: Requirements 1.1**

### Property 2: Language Detection Accuracy

*For any* text sample in a supported language, the Language_Detector should identify the correct language with at least 95% accuracy across a diverse corpus.

**Validates: Requirements 1.4**

### Property 3: Primary Language Selection

*For any* text containing multiple languages, the Language_Detector should identify the language with the highest character count as the primary language.

**Validates: Requirements 1.5**

### Property 4: Audio Format Compression

*For any* generated audio file, the format should be either MP3 or Opus (compressed formats).

**Validates: Requirements 2.3**

### Property 5: Retry Logic Bounds

*For any* TTS generation failure, the system should retry exactly 3 times before returning an error to the user.

**Validates: Requirements 2.5**

### Property 6: Cache-on-Play Behavior

*For any* audio file played for the first time, the Cache_Manager should store it in local cache after playback begins.

**Validates: Requirements 3.1**

### Property 7: Offline Playback Integrity

*For any* cached audio file, playback should succeed when offline with the same audio content as when online (no degradation).

**Validates: Requirements 3.2**

### Property 8: LRU Cache Eviction

*For any* cache state exceeding 100MB, the Cache_Manager should evict items in least-recently-used order until the cache is under the limit.

**Validates: Requirements 3.3**

### Property 9: Background Sync on Reconnection

*For any* offline-to-online transition, the Cache_Manager should initiate background synchronization of cached resources with the server.

**Validates: Requirements 3.4**

### Property 10: Voice Input Activation

*For any* audio playback completion event, the Voice_Input_Handler should transition to active state and indicate readiness for questions.

**Validates: Requirements 4.1**

### Property 11: Recording Duration Limit

*For any* voice recording session, the Voice_Input_Handler should stop recording at 30 seconds if the user has not stopped it manually.

**Validates: Requirements 4.2**

### Property 12: Transcription Display

*For any* completed transcription, the system should display the transcribed text in the UI for user confirmation.

**Validates: Requirements 4.5**

### Property 13: Semantic Retrieval Relevance

*For any* question about a notice, the RAG_System should retrieve passages that contain semantically related content based on embedding similarity.

**Validates: Requirements 5.1**

### Property 14: Answer Grounding

*For any* generated answer, all factual claims in the answer should be directly traceable to content in the source notice (no hallucinations).

**Validates: Requirements 5.3**

### Property 15: Unanswerable Question Handling

*For any* question that cannot be answered from the notice content, the QA_Engine should explicitly state that the information is not available in the notice.

**Validates: Requirements 5.4**

### Property 16: Language Consistency Across Q&A

*For any* Q&A interaction, the answer audio should be generated in the same dialect as the original notice audio.

**Validates: Requirements 5.5, 9.2, 9.4**

### Property 17: Q&A Log Completeness

*For any* completed Q&A interaction, the stored log should contain question text, answer text, timestamp, notice ID, session ID, confidence score, and grounding status.

**Validates: Requirements 6.1, 6.3**

### Property 18: Offline Q&A Queue and Sync

*For any* Q&A interaction completed while offline, the log should be queued locally and persisted to the database when connectivity is restored.

**Validates: Requirements 6.4**

### Property 19: Poll Prompt After Q&A

*For any* completed Q&A session, the system should display a voice poll prompt asking about comprehension.

**Validates: Requirements 7.1**

### Property 20: Sentiment Classification Validity

*For any* poll response, the Sentiment_Analyzer should classify it as exactly one of: positive, neutral, or negative.

**Validates: Requirements 7.2**

### Property 21: Emotion Extraction

*For any* analyzed response, the Sentiment_Analyzer should extract at least one emotion indicator with an associated confidence score.

**Validates: Requirements 7.3**

### Property 22: Sentiment Data Persistence

*For any* analyzed sentiment, the system should store the classification, confidence, emotions, and associated notice ID with timestamp.

**Validates: Requirements 7.4**

### Property 23: Sentiment Aggregation Correctness

*For any* notice with multiple sentiment responses, the aggregated counts (positive, neutral, negative) should sum to the total number of responses.

**Validates: Requirements 7.5**

### Property 24: Comprehension Rate Calculation

*For any* notice with sentiment data, the comprehension rate should equal (positive responses / total responses) × 100.

**Validates: Requirements 8.1**

### Property 25: Top Questions Ranking

*For any* notice with Q&A logs, the top 10 questions should be ranked by frequency in descending order.

**Validates: Requirements 8.2**

### Property 26: Low Comprehension Topic Identification

*For any* set of topics with comprehension rates, only topics with rates below 60% should be identified as low-comprehension topics.

**Validates: Requirements 8.3**

### Property 27: Engagement Metrics Calculation

*For any* notice, engagement metrics (total plays, unique users, average Q&A sessions per user) should be calculated correctly from the underlying event data.

**Validates: Requirements 8.4**

### Property 28: Concurrent Multi-Language Processing

*For any* set of notices in different languages submitted simultaneously, all should be processed successfully without language cross-contamination.

**Validates: Requirements 9.1**

### Property 29: Manual Dialect Override

*For any* notice with auto-detected dialect, if a user manually selects a different dialect, the system should use the manually selected dialect for all subsequent audio generation.

**Validates: Requirements 9.3**

### Property 30: Exponential Backoff on Rate Limits

*For any* sequence of API calls that hit rate limits, the retry delays should follow an exponential backoff pattern (e.g., 1s, 2s, 4s, 8s).

**Validates: Requirements 10.4**

### Property 31: Voice Recording Non-Persistence

*For any* voice recording that is transcribed, the raw audio blob should not be stored in the database after transcription completes.

**Validates: Requirements 11.2**

### Property 32: User Identifier Anonymization

*For any* Q&A log stored in the database, user identifiers should be anonymized (hashed or replaced with session IDs) rather than storing raw user IDs.

**Validates: Requirements 11.3**

### Property 33: Access Control Enforcement

*For any* protected endpoint (notice upload, analytics dashboard), requests without valid authentication/authorization should be rejected with 401/403 status codes.

**Validates: Requirements 11.4, 11.5**

### Property 34: Localized Error Messages

*For any* error that occurs, the error message displayed to the user should be in the user's selected language.

**Validates: Requirements 12.1**

### Property 35: OCR Fallback to Manual Entry

*For any* OCR extraction failure, the system should present a manual text entry interface as a fallback option.

**Validates: Requirements 12.2**

### Property 36: TTS Provider Fallback Chain

*For any* TTS generation failure with the primary provider, the system should attempt at least one alternative provider before returning an error.

**Validates: Requirements 12.3**

### Property 37: Database Unavailability Queue

*For any* database write operation that fails due to connectivity, the operation should be queued locally and retried automatically when connectivity is restored.

**Validates: Requirements 12.4**

### Property 38: Error Logging Context

*For any* error that occurs, the error log should include timestamp, error type, stack trace, user context, and relevant request parameters.

**Validates: Requirements 12.5**

### Property 39: Push Notification Registration

*For any* user who opts in to notifications, the system should successfully register a push notification subscription and store the subscription endpoint.

**Validates: Requirements 13.4**

### Property 40: Offline UI Indicator

*For any* offline state, the PWA should display a visible offline indicator in the user interface.

**Validates: Requirements 13.5**

### Property 41: Playback Speed Range

*For any* playback speed setting, the Audio_Player should accept and apply speeds in the range [0.5, 2.0] and reject speeds outside this range.

**Validates: Requirements 14.1**

### Property 42: Independent Volume Control

*For any* volume adjustment in the Audio_Player, the change should not affect the device's system volume.

**Validates: Requirements 14.2**

### Property 43: Visual Playback Indicators

*For any* audio playback in progress, the Audio_Player should display visual progress indicators (waveform, progress bar, or time elapsed).

**Validates: Requirements 14.3**

### Property 44: Audio Regeneration Request

*For any* generated audio, users should be able to request regeneration, which should create a new audio file with the same text and dialect.

**Validates: Requirements 14.4**

### Property 45: Preview Mode Availability

*For any* generated audio, community leaders should have access to a preview mode before the notice is distributed to the community.

**Validates: Requirements 15.1**

### Property 46: Text Editing Before Audio Generation

*For any* extracted text, community leaders should be able to edit the text, and the edited version should be used for audio generation.

**Validates: Requirements 15.2**

### Property 47: Audio Regeneration on Text Edit

*For any* text edit made by a community leader, the system should regenerate the audio using the edited text rather than the original extracted text.

**Validates: Requirements 15.3**

### Property 48: Approval Status Tracking

*For any* notice, the system should track whether it has been reviewed and approved by a community leader, and this status should be queryable.

**Validates: Requirements 15.4**

### Property 49: Distribution Gating on Approval

*For any* notice that has not been approved, attempts to distribute it to the community should be blocked until approval is granted.

**Validates: Requirements 15.5**

## Error Handling

### Error Categories

**1. Input Validation Errors**
- Invalid file format or size
- Empty or malformed text input
- Invalid language/dialect codes
- Out-of-range parameter values

**Response Strategy:** Return 400 Bad Request with descriptive error message in user's language. Do not retry.

**2. External Service Errors**
- Gemini API failures (OCR, Q&A)
- HuggingFace TTS failures
- OpenAI Whisper failures

**Response Strategy:** Implement exponential backoff with 3 retry attempts. If all retries fail, attempt fallback providers where available. Log errors with full context. Return 503 Service Unavailable if all options exhausted.

**3. Database Errors**
- Connection failures
- Query timeouts
- Constraint violations

**Response Strategy:** For transient errors (connection, timeout), retry with exponential backoff. For write operations, queue locally if offline. For constraint violations, return 409 Conflict. Log all database errors.

**4. Cache Errors**
- Cache quota exceeded
- Cache corruption
- Service worker registration failure

**Response Strategy:** Attempt cache cleanup and retry. If cache is corrupted, clear and rebuild. If service worker fails, fall back to network-only mode. Notify user of degraded offline capability.

**5. Authentication/Authorization Errors**
- Missing or invalid tokens
- Insufficient permissions
- Expired sessions

**Response Strategy:** Return 401 Unauthorized or 403 Forbidden immediately. Do not retry. Redirect to login if session expired.

### Error Recovery Patterns

**Retry with Exponential Backoff:**
```typescript
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await operation()
    } catch (error) {
      if (attempt === maxRetries) throw error
      const delay = baseDelay * Math.pow(2, attempt)
      await sleep(delay)
    }
  }
  throw new Error('Max retries exceeded')
}
```

**Offline Queue Pattern:**
```typescript
class OfflineQueue {
  private queue: Operation[] = []
  
  async enqueue(operation: Operation): Promise<void> {
    this.queue.push(operation)
    await this.persistQueue()
  }
  
  async processQueue(): Promise<void> {
    while (this.queue.length > 0 && navigator.onLine) {
      const operation = this.queue[0]
      try {
        await operation.execute()
        this.queue.shift()
        await this.persistQueue()
      } catch (error) {
        if (isTransientError(error)) {
          break // Stop processing, will retry later
        } else {
          this.queue.shift() // Remove permanently failed operation
          await this.logError(operation, error)
        }
      }
    }
  }
}
```

**Fallback Provider Pattern:**
```typescript
async function generateAudioWithFallback(
  text: string,
  dialect: string
): Promise<AudioResult> {
  const providers = [primaryTTSProvider, secondaryTTSProvider]
  
  for (const provider of providers) {
    try {
      return await provider.generateAudio(text, dialect)
    } catch (error) {
      console.warn(`Provider ${provider.name} failed:`, error)
      if (provider === providers[providers.length - 1]) {
        throw new Error('All TTS providers failed')
      }
    }
  }
}
```

### Error Monitoring

All errors should be logged with structured data for monitoring:

```typescript
interface ErrorLog {
  timestamp: Date
  errorType: string
  errorMessage: string
  stackTrace: string
  userId?: string
  sessionId: string
  noticeId?: string
  requestPath: string
  requestParams: Record<string, any>
  userAgent: string
  networkStatus: 'online' | 'offline'
}
```

Critical errors (all retries exhausted, data corruption, security violations) should trigger alerts to administrators.

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Together, these provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness.

### Property-Based Testing Configuration

**Library Selection:**
- **TypeScript/JavaScript**: fast-check
- **Python** (if used for backend utilities): Hypothesis

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `// Feature: govspeak, Property {number}: {property_text}`

**Example Property Test Structure:**

```typescript
import fc from 'fast-check'

// Feature: govspeak, Property 1: File Upload Validation
describe('File Upload Validation', () => {
  it('should accept valid files and reject invalid files', () => {
    fc.assert(
      fc.property(
        fc.record({
          format: fc.constantFrom('jpeg', 'png', 'webp', 'gif', 'bmp'),
          size: fc.integer({ min: 0, max: 15 * 1024 * 1024 })
        }),
        (file) => {
          const isValid = validateFile(file)
          const shouldBeValid = 
            ['jpeg', 'png', 'webp'].includes(file.format) && 
            file.size <= 10 * 1024 * 1024
          
          expect(isValid).toBe(shouldBeValid)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```

### Unit Testing Strategy

**Focus Areas for Unit Tests:**
1. **Edge Cases**: Empty inputs, boundary values, special characters
2. **Error Conditions**: Network failures, invalid responses, timeouts
3. **Integration Points**: API contracts, database schemas, cache behavior
4. **Specific Examples**: Known good/bad inputs, regression tests

**Example Unit Test:**

```typescript
describe('OCR Service', () => {
  it('should return error for low-quality images', async () => {
    const lowQualityImage = loadTestImage('blurry.jpg')
    const result = await ocrService.extractText(lowQualityImage)
    
    expect(result.error).toBeDefined()
    expect(result.error).toContain('insufficient quality')
  })
  
  it('should extract text from clear image', async () => {
    const clearImage = loadTestImage('clear-notice.jpg')
    const result = await ocrService.extractText(clearImage)
    
    expect(result.text).toBeDefined()
    expect(result.confidence).toBeGreaterThan(0.9)
  })
})
```

### Integration Testing

**Critical Integration Points:**
1. **OCR → Language Detection → TTS Pipeline**: End-to-end notice processing
2. **Voice Input → STT → RAG → Q&A → TTS Pipeline**: End-to-end Q&A flow
3. **Offline Queue → Sync**: Offline-to-online data synchronization
4. **Cache → Service Worker → UI**: Offline playback functionality

**Integration Test Example:**

```typescript
describe('Notice Processing Pipeline', () => {
  it('should process notice from upload to audio generation', async () => {
    // Upload notice
    const uploadResult = await uploadNotice(testImage)
    expect(uploadResult.status).toBe('processing')
    
    // Wait for OCR
    await waitFor(() => uploadResult.status === 'completed')
    
    // Verify text extraction
    expect(uploadResult.extractedText).toBeDefined()
    expect(uploadResult.detectedLanguage).toBeDefined()
    
    // Verify audio generation
    expect(uploadResult.audioUrl).toBeDefined()
    
    // Verify audio is playable
    const audio = await fetchAudio(uploadResult.audioUrl)
    expect(audio.format).toMatch(/mp3|opus/)
  })
})
```

### Performance Testing

While not part of automated unit/property tests, performance should be monitored:

**Key Metrics:**
- OCR extraction time: < 3 seconds (p95)
- Audio generation time: < 5 seconds (p95)
- Q&A response time: < 3 seconds (p95)
- Cache hit rate: > 80%
- Offline availability: > 99%

**Monitoring Tools:**
- Vercel Analytics for API response times
- Supabase monitoring for database performance
- Custom metrics logged to analytics for AI service latency

### Test Data Generation

**For Property-Based Tests:**
- Use fast-check generators for random inputs
- Create custom generators for domain-specific types (dialects, notice content)
- Ensure generators cover edge cases (empty strings, special characters, boundary values)

**For Unit Tests:**
- Maintain a test fixture library with known good/bad examples
- Include real-world examples from production (anonymized)
- Cover all supported languages and dialects in test data

### Continuous Integration

**Test Execution:**
- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests before deployment
- Run performance tests weekly

**Coverage Goals:**
- Line coverage: > 80%
- Branch coverage: > 75%
- Property coverage: 100% of design properties implemented as tests
