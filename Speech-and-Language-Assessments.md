





---

## audioFile
- `containsPII` *(string)*
- `spliceTimestamps` *(array)*
- `dateSpliced` *(string)*
- `splicedBeepFrequency` *(string)*
- `lowVoice` *(string)*
- `silenceDetected` *(string)*
- `backgroundVoicesDetected` *(string)*
- `noiseDetected` *(string)*
- `filename` *(string)*
- `transcript` *(string)*
- `tokens` *(array of objects)*
  - `start` *(number)*
  - `end` *(number)*
  - `text` *(string)*
- `md5Hash` *(string)*
- `annotatedTranscript` *(string)*
- `id` *(string)*
- `batchId` *(string)*
- `participantUID` *(string)*
- `sessionNumber` *(string)*
- `language` *(string)*
- `duration` *(string)*
- `creationDate` *(string)*
- `taskMetadata` *(object)*
  - `audioStimulusId` *(string)*
  - `duration` *(string)*
  - `filename` *(string)*
  - `isPromptShown` *(string)*
  - `stimulusType` *(string)*
  - `taskType` *(string)*

---



---

### tasksMetadata *(array of objects)*

Each object may include:

- `orderDisplayed` *(string)*
- `duration` *(string)*
- `filename` *(string)*
- `isPromptShown` *(string)*
- `stimulusType` *(string)*
- `taskType` *(string)*

**Optional fields depending on task type**:

- `pictureStimulusId` *(string)*
- `audioStimulusId` *(string)*
- `textStimulusId` *(string)*
- `answers` *(array of strings)*
- `responseTime` *(string)*
- `total` *(string)*
- `sleepinessAnswer` *(string)*
- `circlesPresented` *(string)*
- `correctHitsOnCircles` *(string)*
- `correctHitsReactionTime` *(array of strings)*
- `maxCorrectHitReactionTime` *(string)*
- `meanAllHitsReactionTime` *(string)*
- `meanCorrectHitsReactionTime` *(string)*
- `medianCorrectHitReactionTime` *(string)*
- `minCorrectHitReactionTime` *(string)*
- `practiceAttempts` *(string)*
- `practiceTimedOut` *(string)*
- `testTimedOut` *(string)*

























# Audio File Metafile Parameters 
These parameters are captured at the time of the recording, and also include post processing information, such as the transcript and quality metrics

## audioFile 
Class that contains information about the audio recording with the following attributes

> ### App Language Used 

> **Variable Name:** language

> **TYPE:** String

> This descibes the language of the app instructions, stimuli, including the questions, storytelling and story recall stimuli. The following values are available

> * "en-US" for US English
> * "sp-SP" for Spain Spanish
> * "ca-SP" for Spain Catalan
> * "sv-SE" for Sweden Swedish

> Although SpeechDx is launched in multiple english speaking countries, a single language pack has been employed for English

<br>

> ### Date of Audio clip Creation 

> **Variable Name:** creationDate

> **TYPE:** Datetime

> The date the audio clip was created
<br>

> ### Duration of Audio Clip 

> **Variable Name:** duration

> **TYPE:** Integer

> The duration of the audio clip in seconds
<br>

> ### Original Clip contained PII ? 

> **Variable Name:** containsPII

> **TYPE:** Boolean

> True if the original clip was found to contain PII, False if not. Notwithstanding the original designation, the clip and transcripts in this file should now be free of PII as a manual process of redaction has preceded.
<br>

> ### Timestamps of PII identified in the Review  

> **Variable Name:** spliceTimestamps

> **TYPE:** Dictionary (timestamps Array)

> Array containing the timestamps of the beginning and end of any PII identified. The original format of the Dictionary includes the labels "start" and "stop"
<br>

> ### Date of PII redaction 

> **Variable Name:** dateSpliced

> **TYPE:** Date

> Date that PII was manually redacted
<br>

> ### Frequency of redacted beep 

> **Variable Name:** splicedBeepFrequency

> **TYPE:** Integer

> The frequency of the beep masking the PII identified in Hz. Default is 2000Hz
<br>

> ### Quality Check: Speaking in low Voice Detected ?

> **Variable Name:** lowVoice

> **TYPE:** Boolean

> True if the reviewer has classified that the person speaking in this audio clip did so at a low volume. False if not. 
<br>

> ### Quality Check: Silence Detected instead of Voice ?

> **Variable Name:** silenceDetected

> **TYPE:** Boolean

> True if the reviewer has not identified any voice in this audio clip, but silence throughout. False if not
<br>

> ### Quality Check: Other Voices Detected ?

> **Variable Name:** backgroundVoicesDetected

> **TYPE:** Boolean

> True if the reviewer has identified more than one voices in the audio clip. These voices can be another person sitting next to the participant, or it could be a TV set on, or other voices that can interfere with the Automatic Speech Recognition software.
<br>

> ### Quality Check: Noise Detected in the Audio Clip ?

> **Variable Name:** noiseDetected

> **TYPE:** Boolean

> True if the reviewer has identified excessive background noise in the audio clip. Any source of noise that interferes with the acoustic properties of the voice. False if not
<br>

> ### Voice Transcript

> **Variable Name:** transcript

> **TYPE:** String

> A string containing the full transcript of the audio clip, produced by ASR and manually edited for maximum accuracy. This string does not contain annotation like disfluencies etc. All PII sections have been replaced with the string [PII].
<br>

> ### Word-Level Timestamped Transcription 

> **Variable Name:** tokens

> **TYPE:** Dictionary, with the following key-value pairs

>> "start": float XXX.XX

>> "end": float XXX.XX 

>> "text": string

> Each key-value pair contains a transcribed word and its beginning and ending timestamp. The timestamp is from the beginning of the audio clip and is expressed in seconds. Some of the disfluency annotations may not have the correct timestamp due to their manual placement. 
<br>

> ### Voice _Annotated_ Transcript

> **Variable Name:** annotatedTranscript

> **TYPE:** String

> A string containing the full transcript of the audio clip, produced by ASR and manually edited for maximum accuracy. This string contains annotations like disfluencies, pauses etc (see annotation rules below).

<br>


***

# Text Annotation Rules
<table>
  <tr>
    <th>Description of  an event</th>
    <th>Symbol</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>Personal identifiable information</td>
    <td>"PII"</td>
    <td>Next Mrs “surname” I’ll ask you to tell me that story again.</td>
    <td>In the transcripts, redact these identifying forms from the final transcription.</td>
  </tr>
  <tr>
    <td>Pause</td>
    <td>(.)</td>
    <td>She went to the (.) shop</td>
    <td>Indicates a pause within an utterances (less than 2sec length).</td>
  </tr>
  <tr> 
    <td>Filled pauses</td>
    <td>&-c, &-ah, &-hm, &-mm, &-uh, &-uhm, &-um, &-you_know, &-eh, &-er, &-ew </td>
    <td>I think, &-hm, that there others attending this event.</td>
    <td>To indicate conventional fillers or false word starts. Multiword fillers should be connected with an underscore to avoid wrong word count.</td>
  </tr>
  <tr>
    <td>Phonological fragments</td>
    <td>&+</td>
    <td>&+fo four small children were sitting at the &+sta station.</td>
    <td>If someone starts but doesn’t finish a word.</td>
  </tr>
  <tr>
    <td>Retracing with Correction</td>
    <td>[//]</td>
    <td>I wanted [//] & I thought I wanted to invite Margie.</td>
    <td>A speaker begins to say something, stops and then edits/improves his word with a section repeated.</td>
  </tr>
  <tr>
    <td>Made-up word form (Coding errors)</td>
    <td>[*]</td>
    <td>he had two mouses [*].</td>
    <td>If someone uses made up words..</td>
  </tr>
  <tr>
    <td>Unintelligible words</td>
    <td>x</td>
    <td>She went to the x. She said xxx </td>
    <td>f it’s an unintelligible word use one ‘x’. If it’s a few words or a phrase use ‘xxx’ </td>
  </tr>
  <tr>
    <td>Best guess</td>
    <td>[?]</td>
    <td>She was a scrubber [?]. She was robbed of <fifteen dollars> [?]</td>
    <td>When you think you recognize the word(s), but you are not completely sure. This symbol marks this in relation to the single preceding word or the previous group of words enclosed in angle brackets.</td>
  </tr>
  <tr>
    <td>Prolonged sound or syllable</td>
    <td>:</td>
    <td>She went to the police station a:nd reported that she was robbed o:n State street. </td>
    <td>Use when somebody is extending a sound or syllable. Can often be seen when people are thinking what to say next.</td>
  </tr>
  <tr>
    <td>Comment</td>
    <td>[% text]</td>
    <td>She was going to +… [% somebody else is whispering to the participant].</td>
    <td>If you need to add your own comment in the transcription.</td>
  </tr>
</table>

### Hash of the audio content

**Variable Name:** md5Hash  
**TYPE:** String  
A hexadecimal string representing the MD5 hash of the audio content. Used for verifying file integrity and detecting duplicates.  
<br>

### Audio Batch Identifier

**Variable Name:** batchId  
**TYPE:** String  
Identifier string for the batch in which the audio was processed or collected. Helps in tracing back audio to specific collection windows.  
<br>

### Audio Session Number

**Variable Name:** sessionNumber  
**TYPE:** String  
Unique identifier for the session during which the audio was recorded. This allows cross-referencing with session metadata.  
<br>

### Task Metadata for this Audio File

**Variable Name:** taskMetadata  
**TYPE:** Dictionary  
Contains metadata specific to the task that produced this audio file.  
- audioStimulusId – ID of the audio stimulus used  
- duration – Duration in seconds  
- filename – Audio file name (e.g., task04.flac)  
- isPromptShown – Whether a prompt was shown (Boolean)  
- stimulusType – Type of stimulus (e.g., OPEN_ENDED_QUESTION)  
- textStimulusId – ID of the text stimulus  
- taskType – General task type classification  
<br>

***




# Root Level Information Tree
- `audioFile` *(object)*
- `session` *(object)*
- `participantId` *(string)*
- `siteId` *(string)*


### Audio File Name
**Variable Name:** audioFile  
**TYPE:** String  
Identifier string containing the name of the audio file (flac) that this metafile refers to.  
<br>

### Participant ID
**Variable Name:** participantId  
**TYPE:** String  
Identifier string containing the pseudoanonymized participant ID that these audio and meta files came from  
<br>

### Site ID
**Variable Name:** siteId  
**TYPE:** String  
Identifier string containing the Name of the Site that this participant came from.  
<br>

### Session Number
**Variable Name:** sessionNumber  
**TYPE:** String  
Identifier string denoting which session this is (e.g., "session03").  
<br>



# session Level Information
Class with information on the entire session of which current task was part of.
Contains information on the date and duration of the entire session, as well as stimuli and results from other tasks that were performed in this session.  

## session
- `id` *(string)*
- `participantUID` *(string)*
- `pretestMetadata` *(object)*
  - `backgroundNoiseCheckMetadata`
    - `backgroundNoiseLevelAtStart` *(string)*
    - `backgroundNoiseLevelPromptShowed` *(string)*
  - `batteryCheckMetadata`
    - `batteryLevelAtStart` *(string)*
    - `batteryLevelPromptShowed` *(string)*
  - `brightnessCheckMetadata`
    - `brightnessLevelAtStart` *(string)*
    - `brightnessLevelPromptShowed` *(string)*
  - `devicePostureCheckMetadata`
    - `devicePostureLevelAtStart` *(string)*
    - `devicePostureLevelPromptShowed` *(string)*
  - `internetConnectionCheckMetadata`
    - `internetConnectionLevelPromptShowed` *(string)*
    - `internetConnectionPresent` *(string)*
  - `volumeCheckMetadata`
    - `volumeLevelAtStart` *(string)*
    - `volumeLevelPromptShowed` *(string)*
- `sessionNumber` *(string)*
- `sessionMetadata` *(object)*
  - `sessionDayOfWeek` *(string)*
  - `sessionDurationSeconds` *(string)*
  - `sessionEndDateTime` *(string)*
  - `sessionNumber` *(string)*
  - `sessionRetake` *(string)*
  - `sessionStartDateTime` *(string)*
  - `sessionWindow` *(array of strings)*



### Session Identifier

**Variable Name:** id  
**TYPE:** String (UUID)  
A unique identifier for the entire testing session. This allows linking various test modalities and time points for the same individual.  
<br>



### sessionMetadata

#### Day of the Week

**Variable Name:** sessionDayOfWeek  
**TYPE:** String  
The day of the week when the session took place (e.g., "WEDNESDAY").  
<br>

#### Duration of the Session

**Variable Name:** sessionDurationSeconds  
**TYPE:** Integer  
The duration of the session in seconds.  
<br>

#### Start Time of the Session

**Variable Name:** sessionStartDateTime  
**TYPE:** Datetime  
Timestamp when the session began.  
<br>

#### End Time of the Session

**Variable Name:** sessionEndDateTime  
**TYPE:** Datetime  
Timestamp when the session ended.  
<br>

#### Session Retake Indicator

**Variable Name:** sessionRetake  
**TYPE:** Boolean  
True if this session was a retake. False otherwise.  
<br>

#### Session Validity Window

**Variable Name:** sessionWindow  
**TYPE:** Array of Dates  
A two-element array marking the allowed window for session validity (start and end dates).  
<br>

### pretestMetadata

Each check below verifies the conditions before the session begins.

#### Background Noise Check

- backgroundNoiseLevelAtStart – Integer level at session start  
- backgroundNoiseLevelPromptShowed – Boolean indicating if a prompt to reduce noise was shown  
<br>

#### Battery Check

- batteryLevelAtStart – Integer battery level at start (percentage)  
- batteryLevelPromptShowed – Whether a prompt was shown to charge the device  
<br>

#### Brightness Check

- brightnessLevelAtStart – Initial screen brightness  
- brightnessLevelAfterPrompt – Brightness after user responded to prompt  
- brightnessLevelPromptShowed – Whether prompt was shown to increase brightness  
<br>

#### Device Posture Check

- devicePostureLevelAtStart – Integer value indicating device angle or stability  
- devicePostureLevelPromptShowed – Prompt shown if improper angle detected  
<br>

#### Internet Connection Check

- internetConnectionPresent – Boolean, True if connection is active  
- internetConnectionLevelPromptShowed – Whether prompt to fix connectivity was shown  
<br>

#### Volume Check

- volumeLevelAtStart – Integer volume level  
- volumeLevelPromptShowed – Whether prompt to increase volume was shown  
<br>

***







## session tasksMetadata

Each object in the tasksMetadata array represents a task the participant completed.

A total of 12 tasks are completed in each session:
- task 1. Picture Description 1 (new picture is shown in each session)
- task 2. PHQ-8 Questionaire
- task 3. Karolinska Sleepiness Scale Questionaire
- task 4. Open ended Question 1 (the same question is asked in all sessions)
- task 5. Open ended Question 2 (the same question is asked in all sessions)
- task 6. Open ended Question 3 (a new question is asked in each session)
- task 7. Picture Recall (asking to recall the picture shown in the the beginning)
- task 8. Story Recall 1 (a new short story is narrated in each session)
- task 9. Psychomotor Vigilance Test (PVT)
- task 10. Story Recall 2 (a new long story is narrated in each session)
- task 11. Story Telling (a new picture and prompt is presented in each session)
- task 12. Picture Description 2 (the same picture is shown in all sessions)
<br>

### Common Fields for Stimulus Tasks

- orderDisplayed – The position in the sequence this task appeared. A total of 12 tasks are completed.  
- duration – Time taken to complete the task (seconds)  
- filename – Audio filename associated with this task  
- isPromptShown – Boolean, whether a prompt was shown  
- stimulusType – Type of stimulus (e.g., OPEN_ENDED_QUESTION)  
- taskType – General category (e.g., "Stimulus")  
- audioStimulusId or textStimulusId – Depending on task type  
- pictureStimulusId – Used if stimulus is image-based  
<br>

### PHQ-8 Questionnaire Task

- answers – Array of integer responses to PHQ-8  
- responseTime – Total time to answer the questionnaire (seconds)  
- total – Score sum of all responses  
- taskType – Always "PHQ-8"  
<br>

### Sleepiness Scale Task

- sleepinessAnswer – Integer scale value indicating current sleepiness level  
- responseTime – Response time in seconds  
- taskType – Always "SleepinessScale"  
<br>

### Psychomotor Vigilance Task (PVT)

- circlesPresented – Number of circle stimuli shown  
- correctHitsOnCircles – Number of correct responses  
- correctHitsReactionTime – Array of reaction times for correct hits  
- meanCorrectHitsReactionTime – Average response time for correct hits  
- medianCorrectHitReactionTime – Median of correct hit times  
- minCorrectHitReactionTime / maxCorrectHitReactionTime – Min/max response time  
- meanAllHitsReactionTime – Mean response time including all responses  
- practiceAttempts – Number of practice rounds attempted  
- practiceTimedOut – Boolean for timeout in practice  
- testTimedOut – Boolean for timeout during test  
- tapCoordinates – List of x,y coordinates where taps occurred  
- meanTapCoordinates – Average tap location  
- sdTapCoordinates – Standard deviation of tap coordinates  

#### uiConfiguration

- circleColor – 32-bit color code of circle  
- circleDiameter – Size of circle (proportion of screen)  
- crossColor – Color of cross distractor  
- crossLineWidth – Line width of cross  
- crossSize – Size of cross  
<br>

#### constants

- circleProbability – Likelihood of circle appearing over cross  
- countdown – Seconds countdown before task starts  
- cutoffReactionTime – Time above which response is ignored  
- delayIntervalMin/Max – Time delay ranges before showing stimulus  
- practiceCorrectActionsInARow – Required practice successes to proceed  
- practiceMaxAttempts – Max attempts allowed in practice  
- predefinedShapesForPractice – List of shapes shown during practice  
- timeoutForReaction – Time limit to respond  
- totalNumberOfTrials – Total trials in the test  
<br>

***

## person_id

**Variable Name:** person_id  
**TYPE:** Integer  
Internal identifier for the participant. This is anonymized and does not contain PII.  
<br>

























