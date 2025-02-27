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
> * "se-SE" for Sweden Swedish



"US-standard". Although SpeechDx is launched in multiple english speaking countries, a single language pack has been employed for English


> ### Date of Audio clip Creation 

> **Variable Name:** creationDate

> **TYPE:** Datetime

> The date the audio clip was created


> ### Duration of Audio Clip 

> **Variable Name:** duration

> **TYPE:** Integer

> The duration of the audio clip in seconds


> ### Original Clip contained PII  

> **Variable Name:** containsPII

> **TYPE:** Boolean

> True if the original clip was found to contain PII, False if not. Notwithstanding the original designation, the clip and transcripts in this file should now be free of PII as a manual process of redaction has preceded.


> ### Timestamps of PII identified in the Review  

> **Variable Name:** spliceTimestamps

> **TYPE:** Dictionary (timestamps Array)

> Array containing the timestamps of the beginning and end of any PII identified. The original format of the Dictionary includes the labels "start" and "stop"


> ### Date of PII redaction 

> **Variable Name:** dateSpliced

> **TYPE:** Date

> Date that PII was manually redacted


> ### Frequency of redacted beep 

> **Variable Name:** splicedBeekFrequency

> **TYPE:** Integer

> The frequency of the beep masking the PII identified in Hz. Default is 2000Hz


> ### Quality Check: Speaking in low Voice Detected

> **Variable Name:** lowVoice

> **TYPE:** Boolean

> True if the reviewer has classified that the person speaking in this audio clip did so at a low volume. False if not. 


> ### Quality Check: Silence Detected instead of Voice

> **Variable Name:** silenceDetected

> **TYPE:** Boolean

> True if the reviewer has not identified any voice in this audio clip, but silence throughout. False if not


> ### Quality Check: Other Voices Detected

> **Variable Name:** backgroundVoicesDetected

> **TYPE:** Boolean

> True if the reviewer has identified more than one voices in the audio clip. These voices can be another person sitting next to the participant, or it could be a TV set on, or other voices that can interfere with the Automatic Speech Recognition software.


> ### Quality Check: Noise Detected in the Audio Clip

> **Variable Name:** noiseDetected

> **TYPE:** Boolean

> True if the reviewer has identified excessive background noise in the audio clip. Any source of noise that interferes with the acoustic properties of the voice. False if not


> ### Voice Transcript

> **Variable Name:** transcript

> **TYPE:** String

> A string containing the full transcript of the audio clip, produced by ASR and manually edited for maximum accuracy. This string does not contain annotation like disfluencies etc. All PII sections have been replaced with the string [PII].


> ### Word-Level Timestamped Transcription 

> **Variable Name:** tokens

> **TYPE:** Dictionary, with the following key-value pairs

>> "start": float XXX.XX

>> "end": float XXX.XX 

>> "text": string

> The 











Site from which this particular audio clip has been obtained. SpeechDx has been working with the following Sites

"Boston University ADRC 01"

"Barcelona Brain Health Institute 03"

"BarcelonaBeta Brain Research Center 04"

"Ace Alzheimer Center 05"

"Bogalusa Heart Study 06"

"Australian Imaging Biomarkers and Lifestyle Study"

## Language Pack


++++

## Interface Language
Language that has been used to interface the app with the participant. It contains the audible and written prompts that are projected during the test. The following values are available

"English"

