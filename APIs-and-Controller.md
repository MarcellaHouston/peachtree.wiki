All requests made from the frontend to the backend will require an authorization token to distinguish which user is making the request. For now, this will just be the user's username:

Header:

| Parameter     | Value       |
| ------------- | ----------- |
| Authorization | \<user id\> |

Request and response bodies will all be a string in JSON format.

---
# Schema
## Goal Schema

| Key         | Type    | Required | Description                                                                                                                |
| ----------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------------------- |
| name        | string  | yes      | Title for goal.                                                                                                            |
| id          | integer | no       | ID of goal that corresponds to primary key in SQL database. If left empty (i.e. goal creation), a new id will be assigned. |
| description | string  | no       | Description of goal.                                                                                                       |
| measurable  | string  | yes      | Determines what counts as progress towards the goal. Must be one of: "completion, scalar, count, range"                    |
| start_date  | date    | no       | Start date of goal. If left unassigned, will be the current date.                                                          |
| end_date    | date    | yes      | Target end date of goal.                                                                                                   |
| user        | string  | yes      | Username of associated user(s).                                                                                            |

## Task Schema
| Key              | Type    | Required | Description                                                                                                      |
| ---------------- | ------- | -------- | ---------------------------------------------------------------------------------------------------------------- |
| task             | string  | yes      | Description of task.                                                                                             |
| weekly_frequency | integer | yes      | How many times a week a task needs to be done.                                                                   |
| weight           | integer | yes      | Story points style of time needed to complete task.                                                              |
| days_of_week     | string  | no       | Comma delimited list of available days of week to complete a rep of this task. If left blank, will be every day. |
| start_date       | date    | yes      | Start date of goal.                                                                                              |
| end_date         | date    | yes      | End date of goal.                                                                                                |
| impetus          | integer | yes      | An integer between 1-5, representing the ease of starting a task.                                                |

---
# CRUD API

## Get user goals

Endpoint: \[Post\] BACKEND/goals

**Request body**

| Key        | Type | Required | Description                   |
| ---------- | ---- | -------- | ----------------------------- |
| start_date | Date | no       | Start date to get goals from. |
| end_date   | Date | no       | End date to get goals from.   |

Note: default behavior will return goals for the past 7 days.

**Response body**

| Key   | Type   | Description                                 |
| ----- | ------ | ------------------------------------------- |
| goals | string | JSON object of goals in Goal Schema format. |


## Create user goals

Endpoint: \[Post\] BACKEND/goals/create

**Request body**

| Key  | Type   | Required | Description                    |
| ---- | ------ | -------- | ------------------------------ |
| goal | string | yes      | JSON object of goal to modify. |

**Response body**

No response body. Refer to status code for success status.

## Update user goals

Endpoint: \[Post\] BACKEND/goals/update

**Request body**

| Key      | Type   | Required | Description                   |
| -------- | ------ | -------- | ----------------------------- |
| goal     | string | yes      | JSON object of goal to modify |

**Response body**

No response body. Refer to status code for success status.

## Snooze goal

Endpoint: \[Post\] BACKEND/goals/snooze

**Request body**

| Key   | Type | Required | Description               |
| ----- | ---- | -------- | ------------------------- |
| id    | int  | yes      | ID of goal to snooze.     |
| weeks | int  | yes      | Number of weeks to snooze |

**Response body**

No response body. Refer to status code for success status.

---
# Voice Handler API
## End of Day Summary

Endpoint: \[Post\] BACKEND/stt/eod_summary

**Request header**
| Key     | Type   | Required | Description                                                                     |
| ------- | ------ | -------- | ------------------------------------------------------------------------------- |
| User-ID | string | yes      | Which user's end of day summary we are creating. |
| File-Type   | string  | yes      | The type of the audio file (should be .m4a)                          |


**Request body**

| Key     | Type   | Required | Description                                                                     |
| ------- | ------ | -------- | ------------------------------------------------------------------------------- |
| N/A (raw file data just attached to the body)| bytes (raw binary) | yes      | The raw stream of binary data of the audio file |


**Response body**

| Key      | Type   | Description                                 |
| -------- | ------ | ------------------------------------------- |
| summary | string | The English summary of the transcription produced by the LLM. |
| transcription | string | The transcription from AWS Transcribe. |


---
## Save conversation

Endpoint: \[Post\] BACKEND/stt/save_convo

**Request body**

| Key   | Type | Required | Description               |
| ----- | ---- | -------- | ------------------------- |
| user_id    | string  | yes      | ID of user for which we're saving this conversation for.     |
| transcription | string  | yes     | Transcription of user's eod_summary. |

**Response body**

No response body. Should return status code 204 on success.

---
# Third Party APIs

We will use the `boto3` package to interact with AWS services. To perform a transcribe, we'll need to upload the audio media file to S3, then point Transcribe to the s3 endpoint. These API calls are not RESTful, so refer to these code snippets for how to perform these actions:

Initialize:
```python
import boto3
s3_client = boto3.client('s3')
transcribe = boto3.client('transcribe', region_name='your-region')
```


S3 upload:
```python
s3_client.upload_file(
	Filename=LOCAL_FILE_PATH,
	Bucket=BUCKET_NAME,
	Key=S3_OBJECT_KEY
)
```


Transcribe:
```python
response = transcribe.start_transcription_job(
	TranscriptionJobName='MyTranscriptionJob',
	Media={'MediaFileUri': 's3://your-bucket-name/audio-file.m4a'},
	MediaFormat='mp3',
	LanguageCode='en-US'
)
```

# Amazon S3

Amazon S3, or Amazon Simple Storage Service, is an object storage service. We will use S3 to store our audio files in S3's containers called "lockers" where they can easily be retrieved either by downloading them off of your Amazon S3 bucket through AWS or in your code with
's3://{YOUR_BUCKET_NAME}/{AUDIO_FILE_NAME} as seen above in start_transcription_job


Furthermore, we will use Google Gemma on AWS Bedrock. API doc will be written out when available.