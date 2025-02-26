## Mini Mental State Examination
> **Variable Name:** Mini_Mental_State_Examination

> **Code:** MMSE

> **TYPE:** Integer Timeseries [range 0-30]

The Mini-Mental State Examination (MMSE) is a widely used cognitive screening tool designed to assess cognitive function and detect cognitive impairment, particularly in conditions like dementia and Alzheimer's disease. It consists of a series of questions and tasks that evaluate orientation, memory, attention, language, and visuospatial skills. The test is scored out of 30 points, with higher scores indicating better cognitive function. Generally, a score of 24–30 suggests normal cognition, 19–23 indicates mild cognitive impairment, 10–18 reflects moderate cognitive impairment, and ≤9 signifies severe cognitive impairment. While the MMSE is useful for tracking cognitive changes over time, it is not a definitive diagnostic tool and should be used alongside other assessments for a comprehensive evaluation


## Montreal Cognitive Assessment
> **Variable Name:** MoCA_Total

> **Code:** MOCATOT

> **TYPE:** Integer Timeseries [0-30]

The Montreal Cognitive Assessment (MoCA) is a used to detect mild cognitive impairment (MCI) and early stages of dementia. It assesses various cognitive domains, including attention, memory, language, visuospatial ability, executive function, and orientation. The test is scored out of 30 points, with a score of 26 or higher generally considered normal. Scores between 18–25 suggest mild cognitive impairment, 10–17 indicate moderate impairment, and below 10 reflects severe impairment. Compared to the Mini-Mental State Examination (MMSE), the MoCA is more sensitive in detecting early cognitive decline, particularly in individuals with high education levels.

The total score is comprised of individual scores:


> **Variable Name:** MoCA_Orientation

> **Code:** MOCAORIT

> **TYPE:** Integer Timeseries [0-6]

Orientation (6 points): Evaluates awareness of time and place by asking for the current date, month, year, and location.


> **Variable Name:** MoCA_Memory

> **Code:** MOCAMEM

> **TYPE:** Integer Timeseries [0-5]

Memory (5 points): Tests delayed recall by asking the participant to remember five words after a short delay.


> **Variable Name:** MoCA_Attention

> **Code:** MOCAATT ?

> **TYPE:** Integer Timeseries [0-5]

Memory (5 points): Tests delayed recall by asking the participant to remember five words after a short delay.


> **Variable Name:** MoCA_Language

> **Code:** MOCALAN ?

> **TYPE:** Integer Timeseries [0-3]

Language (3 points): Assesses sentence repetition and verbal fluency by generating words that start with a specific letter.


> **Variable Name:** MoCA_Naming

> **Code:** MOCANAM ?

> **TYPE:** Integer Timeseries [0-3]

Naming (3 points): Requires the identification of three animals (lion, rhinoceros, and camel).


> **Variable Name:** MoCA_Visuospatial_Executive

> **Code:** MOCAVSE ?

> **TYPE:** Integer Timeseries [0-5]

Visuospatial/Executive Function (5 points): Includes a trail-making test, cube drawing, and clock drawing to assess visual organization and problem-solving skills.



> **Variable Name:** MoCA_Abstraction

> **Code:** MOCAABS ?

> **TYPE:** Integer Timeseries [0-2]

Abstraction (2 points): Requires the participant to identify conceptual similarities between two words (e.g., "train" and "bicycle" → both are modes of transportation).


> **Variable Name:** MoCA_Delayed_Recall

> **Code:** MOCADLRC ?

> **TYPE:** Integer Timeseries [0-5]

Delayed Recall (5 points): Tests memory retention by asking the participant to recall the five previously presented words.


## Clinical Dementia Rating - Sum of Boxes
> **Variable Name:** CDR_Sum_of_Boxes

> **Code:** CDRSB

> **TYPE:** Float Timeseries [0-18]

The Clinical Dementia Rating Sum of Boxes (CDR-SB) is a detailed scoring system used to assess the severity of cognitive impairment in individuals with dementia. It evaluates six cognitive and functional domains: memory, orientation, judgment and problem-solving, community affairs, home and hobbies, and personal care. Each domain is scored from 0 (normal) to 3 (severe impairment), and the total score ranges from 0 to 18, with higher scores indicating greater impairment.




## Global Clinical Dementia Rating
> **Variable Name:** Global_CDR

> **Code:** CDRGLOB

> **TYPE:** Float Timeseries [0-3]

The Global Clinical Dementia Rating (CDR) is a tool for assessing the severity of dementia based on cognitive and functional performance. It evaluates six domains: memory, orientation, judgment and problem-solving, community affairs, home and hobbies, and personal care, but the final rating is weighted most heavily on memory. The Global CDR assigns individuals to one of five categories: 0 (normal cognition), 0.5 (very mild dementia), 1 (mild dementia), 2 (moderate dementia), and 3 (severe dementia). This categorical staging helps clinicians and researchers classify dementia severity, guide treatment decisions, and track disease progression. 
