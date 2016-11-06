### Introduction

The PTero workflow service does not know anything in particular about the job services you want to use.  When you submit a workflow, you must supply the url to the job service(s) you want to use as well as all the parameters that will be delivered to them.  Job services must adhere to a common interface, but can otherwise be implemented and behave very differently from one another.  Two examples of job services exist already, namely the [shell-command](http://github.com/vectis/ptero-shell-command) and [lsf](http://github.com/vectis/ptero-lsf) services.

### Specification

A workflow compatible job service must present an HTTP web interface with the endpoints listed below.  These endpoints share a few commonalities.  They **must** all accept `application/json` request bodies and respond with `application/json` response bodies.  They **may** accept gzip encoded requests, and they **may** gzip encode responses.

---

##### PUT /jobs/`<jobId>`
Here `<jobId>` is a string field containing url safe characters.  The job service **must** validate that the `<jobId>` field is unique.  The body of this request is specific to the job service, but **must** accept the following keys:
  * environment - This field is a [json object](http://www.json.org/) representing the environment in which the job will run.  For a job service like the [shell-command](http://github.com/vectis/ptero-shell-command) service, it represents a POSIX environment, but that interpretation is not necessarily the only valid interpretation.  The workflow service injects into this json object, two values `PTERO_WORKFLOW_EXECUTION_URL` and `PTERO_WORKFLOW_SUBMIT_URL` the job service **may** use to query for inputs and set outputs, as well as launch further workflows.
  * webhooks - This field is a json object with keys representing states and values being a list of strings representing urls that will be `POST`ed.  The following webhooks **must** be allowed by the job service: `submitted`, `running`, `failed`, `succeeded`, and `errored`.  When these webhooks are fired is up to the service, however the job service is **expected** to eventually fire one of `failed`, `succeeded`, or `errored`.

In practice, this endpoint is usually validated using [json schema](http://json-schema.org/), so for reference you might want to check out the [json schema for the shell-command service](https://github.com/vectis/ptero-shell-command/blob/master/ptero_shell_command/api/v1/schemas/post_job.json) and the [json schema for the lsf service](https://github.com/vectis/ptero-lsf/blob/master/ptero_lsf/api/v1/schemas/post_job.json).

##### DELETE /jobs/`<jobId>`
The job service **must** not use status code 404 to indicate that a `<jobId>` could not be found.  The workflow service is designed to [retry 404 responses](https://github.com/vectis/ptero-common/blob/master/ptero_common/celery/http.py#L17).  A common alternative is to use status code 410 instead.  The choice to retry 404 responses was driven by deployment decisions (namely using Deis).

##### PATCH /jobs/`<jobId>`
The job service **must** not use status code 404 to indicate that a `<jobId>` could not be found (see DELETE).  This endpoint **must** allow one to update the `status` field to the value `canceled`.  The service **should** do its best to ensure that jobs that are `canceled` are properly ended.