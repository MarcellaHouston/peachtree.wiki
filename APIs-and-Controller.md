<!-- obsidian --><p>All requests made from the frontend to the backend will require an authorization token to distinguish which user is making the request. For now, this will just be the user's username:</p>
<p>Header:</p>

Parameter | Value
-- | --
Authorization | <user id>


<p><strong>Response body</strong></p>
<p>No response body. Refer to status code for success status. Batch transcribe vs streaming transcribe tbd.</p>
<hr>
<h1 data-heading="Third Party APIs">Third Party APIs</h1>
<p>We will use the <code>boto3</code> package to interact with AWS services. To perform a transcribe, we'll need to upload the audio media file to S3, then point Transcribe to the s3 endpoint. These API calls are not RESTful, so refer to these code snippets for how to perform these actions:</p>
<p>Initialize:</p>
<pre><code class="language-python">import boto3
s3_client = boto3.client('s3')
transcribe = boto3.client('transcribe', region_name='your-region')
</code></pre>
<p>S3 upload:</p>
<pre><code class="language-python">s3_client.upload_file(
	Filename=LOCAL_FILE_PATH,
	Bucket=BUCKET_NAME,
	Key=S3_OBJECT_KEY
)
</code></pre>
<p>Transcribe:</p>
<pre><code class="language-python">response = transcribe.start_transcription_job(
	TranscriptionJobName='MyTranscriptionJob',
	Media={'MediaFileUri': 's3://your-bucket-name/audio-file.mp3'},
	MediaFormat='mp3',
	LanguageCode='en-US'
)
</code></pre>
<p>Furthermore, we will use Google Gemma on AWS Bedrock. API doc will be written out when available.</p>