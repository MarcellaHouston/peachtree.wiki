All requests made from the frontend to the backend will require an authorization token to distinguish which user is making the request. For now, this will just be the user's username:

Header:

| Parameter     | Value       |
| ------------- | ----------- |
| Authorization | \<user id\> |

Request and response bodies will all be a string in JSON format.

Note that we have two hosts: BACKEND, the backend Flask app, and HANDLER, the voice handler.

---
# Schema
## Goal Schema

| Key         | Type    | Required | Description                                                                                                                |
| ----------- | ------- | -------- | --- |
| name        | string  | yes      | Title for goal.                                                                                                            |
| id          | integer | no       | ID of goal that corresponds to primary key in SQL database. If left empty (i.e. goal creation), a new id will be assigned. |
| description | string  | no       | Description of goal.                                                                                                       |
| measurable  | string  | yes      | Determines what counts as progress towards the goal. Must be one of: "completion, scalar, count, range"                    |
| start_date  | date    | no       | Start date of goal. If left unassigned, will be the current date.                                                          |
| end_date    | date    | yes      | Target end date of goal.                                                                                                   |
| tasks       | array   | yes      | List of tasks, following Task Schema.                                                                                      |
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


## Update user goals

Endpoint: \[Post\] BACKEND/goals/update
aAll requests made from the frontend to the backend will require an authorization token to distinguish which user is making the request. For now, this will just be the user's username:

Header:

| Parameter     | Value       |
| ------------- | ----------- |
| Authorization | \<user id\> |


Request and response bodies will all be a string in JSON format.

Note that we have two hosts: BACKEND, the backend Flask app, and HANDLER, the voice handler.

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
| tasks       | array   | yes      | List of tasks, following Task Schema.                                                                                      |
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


## Update user goals

Endpoint: \[Post\] BACKEND/goals/update

**Request body**

| Key      | Type   | Required | Description                   |
| -------- | ------ | -------- | ----------------------------- |
| goal     | string | yes      | JSON object of goal to modify |

Note: this endpoint is also used to add a new object by leaving `id` blank.

**Response body**
No response body. Refer to status code for success status.

---
# Voice Handler API
## Request voice input

Endpoint: \[Post\] BACKEND/stt

**Request body**
No request body.

**Response body**

| Key      | Type   | Description                                 |
| -------- | ------ | ------------------------------------------- |
| endpoint | string | Handler endpoint to initiate next API call. |

## Initialize voice input handshake and stream

Endpoint: \[Post\] HANDLER/init

**Request body**

| Key     | Type   | Required | Description                                                                     |
| ------- | ------ | -------- | ------------------------------------------------------------------------------- |
| purpose | string | yes      | Which voice input purpose is being requested. Must be one of: "creation", "log" |
| audio   | media  | yes      | MP3 file for                                                                    |


**Response body**
No response body. Refer to status code for success status. Batch transcribe vs streaming transcribe tbd.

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

Furthermore, we will use an Ollama instance on an S3 instance. API doc will be written out when available.
**Request body**

| Key      | Type   | Required | Description                   |
| -------- | ------ | -------- | ----------------------------- |
| goal     | string | yes      | JSON object of goal to modify |

**Response body**
No response body. Refer to status code for success status.

---
# Voice Handler API
## Request voice input

Endpoint: \[Post\] BACKEND/stt

**Request body**
No request body.

**Response body**

| Key      | Type   | Description                                 |
| -------- | ------ | ------------------------------------------- |
| endpoint | string | Handler endpoint to initiate next API call. |

## Initialize voice input handshake and stream

Endpoint: \[Post\] HANDLER/init

**Request body**

| Key     | Type   | Required | Description                                                                     |
| ------- | ------ | -------- | ------------------------------------------------------------------------------- |
| purpose | string | yes      | Which voice input purpose is being requested. Must be one of: "creation", "log" |
| audio   | media  | yes      | MP3 file for                                                                    |


**Response body**
No response body. Refer to status code for success status. Batch transcribe vs streaming transcribe tbd.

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

Furthermore, we will use an Ollama instance on an S3 instance. API doc will be written out when available.