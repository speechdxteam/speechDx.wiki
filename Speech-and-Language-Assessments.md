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




























***

"Boston University ADRC 01"

"Barcelona Brain Health Institute 03"

"BarcelonaBeta Brain Research Center 04"

"Ace Alzheimer Center 05"

"Bogalusa Heart Study 06"

"Australian Imaging Biomarkers and Lifestyle Study"

## Language Pack


