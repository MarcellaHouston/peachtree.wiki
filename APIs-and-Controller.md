Request and response bodies will all be a string in JSON format, except for STT audio files.

---
# Schema
## Goal Schema


| Key          | Type    | Required | Description                                                                                                                |
| ------------ | ------- | -------- | -------------------------------------------------------------------------------------------------------------------------- |
| id           | integer | no       | ID of goal that corresponds to primary key in SQL database. If left empty (i.e. goal creation), a new id will be assigned. |
| name         | string  | yes      | Title for goal.                                                                                                            |
| description  | string  | no       | Description of goal.                                                                                                       |
| measurable   | string  | yes      | Determines what counts as progress towards the goal. Must be one of: "completion, scalar, count, range"                    |
| start_date   | date    | no       | Start date of goal. If left unassigned, will be the current date.                                                          |
| end_date     | date    | yes      | Target end date of goal.                                                                                                   |
| user_id      | string  | yes      | User id of associated user.                                                                                                |
| days_of_week | string  | no       | Comma delimited list of available days of week to complete a rep of this task.                                             |
| category     | string  | no       | Category the goal is in.                                                                                                   |
| difficulty   | string  | yes      | The difficulty of goal. Must be one of: "easy, medium, hard"                                                               |

## Task Schema
| Key              | Type    | Required | Description                                                                    |
| ---------------- | ------- | -------- | ------------------------------------------------------------------------------ |
| task             | string  | yes      | Description of task.                                                           |
| weekly_frequency | integer | yes      | How many times a week a task needs to be done.                                 |
| weight           | integer | yes      | Story points style of time needed to complete task.                            |
| days_of_week     | string  | no       | Comma delimited list of available days of week to complete a rep of this task. |
| start_date       | date    | yes      | Start date of goal.                                                            |
| end_date         | date    | yes      | End date of goal.                                                              |
| impetus          | integer | yes      | An integer between 1-5, representing the ease of starting a task.              |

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


## Delete goal

Endpoint: \[Post\] BACKEND/goals/delete

**Request body**

| Key     | Type | Required | Description           |
| ------- | ---- | -------- | --------------------- |
| id      | int  | yes      | ID of goal to delete. |


**Response body**

No response body. Refer to status code for success status.

## Complete task

Endpoint: \[Post\] BACKEND/tasks/complete

**Request body**

| Key     | Type    | Required | Description                      |
| ------- | ------- | -------- | -------------------------------- |
| user_id | string  | yes      | ID of user the task belongs to.  |
| task_id | integer | yes      | The task to check/uncheck.       |
| status  | boolean | yes      | True=completed, False=incomplete |


**Response body**

No response body. Refer to status code for success status.


## Complete task

Endpoint: \[Post\] BACKEND/daily_goal_digest

**Request body**

| Key     | Type   | Required | Description                  |
| ------- | ------ | -------- | ---------------------------- |
| user_id | string | yes      | ID of user to get task list. |



**Response body**

No response body. Refer to status code for success status.

## Transcribe Audio File

Endpoint: \[Post\] BACKEND/stt/eod_summary

**Request header**

| Key       | Type   | Required | Description               |
| --------- | ------ | -------- | ------------------------- |
| User-ID   | string | yes      | ID of user                |
| File-Type | string | yes      | File extension: e.g. .m4a |

**Request body**:
Raw binary of audio file.

**Response body**

| Key           | Type   | Description                                |
| ------------- | ------ | ------------------------------------------ |
| summary       | string | Summary of transcription in 2nd person.    |
| transcription | string | Word for word transcription of audio file. |

## Save Transcription

Endpoint: \[Post\] BACKEND/stt/save_convo

**Request body**

| Key           | Type   | Required | Description                                 |
| ------------- | ------ | -------- | ------------------------------------------- |
| user_id       | string | yes      | ID of user                                  |
| transcription | string | yes      | Transcription from /stt/eod_summary to save |


**Response body**

No response body. Refer to status code for success status.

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
	Media={'MediaFileUri': 's3://your-bucket-name/audio-file.mp3'},
	MediaFormat='mp3',
	LanguageCode='en-US'
)
```

Furthermore, we will use Google Gemma on AWS Bedrock. API doc will be written out when available.