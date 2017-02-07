Questions about BRASS Phase 1 Communications API v1.1: 

* We'd like to notify the test harness when the mission fails for reasons other than those specified by `MISSION_ABORTED` status type. We'd also like to notify the test harness when the mission succeeds. Would it be reasonable to add `MISSION_FAILED` and `MISSION_SUCCEEDED` options to the `STATUS` field in `DAS_STATUS` messages?

* (Slide 28) refers to `ADAPTATION_INITIATED` but that doesn't appear anywhere else in the document. What is this? "This event should only be reported after an `ADAPTATION_INITIATED` event and should only be reported once for each `ADAPTATION_INITIATED` event."

* (Slide 31) indicates that the purpose of `TH_ERROR` is "Notification _by the TH_ that a Test Control or Test Action message was not well-formed or was received out of sequence." The rest of the document indicates that `TH_ERROR` are sent by both the TA and the TH.

* (Slide 35) specifies that `ACTION_RESULT` messages should have fields `TIME` and `RESULT` while (Slide 56) specifies that it should have fields `TIME` and `ARGUMENTS`. Our [challenge problem announcement](https://wikis.mit.edu/confluence/display/BRASS/CMU+Robotics+Phase+1+Challenge+Problem+Announcement) and our implementation both follow (Slide 56). Which is correct?

* (Slide 39) specifies that the DAS should terminate if there is a problem accessing the log file. This is the only place it specifies that the DAS should terminate. Why don't we have to terminate in response to other error types? "If the log file cannot be created, accessed, or written to, the DAS must send a Test Control Message of `DAS_ERROR` with an `ERROR` field value of `DAS_LOG_FILE_ERROR` and then terminate." How do we indicate to the TH that we're about to terminate?

* Related to the above, should the DAS terminate/shutdown any time we return a `TH_ERROR` response?

* The phrase `DAS_ERROR` is defined twice: once on (Slide 21) to refer to messages and once on (Slide 40) to refer to logs.

* We are currently adding `DAS_ERROR` entries to the `DAS_LOG_FILE` in some cases, but we are never adding `DAS_INFO` entries. We do plan to create our own logs for diagnostic purposes in a subdirectory of the "/test/" directory by redirecting ROS's internal logging to that directory. Is there any reason that we need to be adding `DAS_INFO` entries?

* Relatedly, we're currently only writing `RUNTIME_ERROR` log messages; the start up errors are `DAS_ERROR`s in the first sense that term is defined, because it's from things in the config file being broken or the log being inaccessible. Is that appropriate? Can you give an example of a start up error that should be written to the log and not `POST`ed to the TH?

* We care currently mostly only logging `DAS_ERROR` entries when we return `TH_ERROR` to the TH as the result of a malformed request, because those `TH_ERROR` messages do not contain a field for human-readable diagnostic commentary. Are there any situations in which we _must_ log a `DAS_ERROR` entry?

* If it's the case that the TH is unreachable *and* the log file isn't accessible, our system crashes. Is that an acceptable level of fault tolerance?

* What do we know about the file system that implements `/test` in terms of concurrency control? Since the JSON format for log messages has each message cross line boundaries, concurrent writes could possibly be interleaved and render the log useless for debugging depending on the particulars of that file system.

* More generally, what is the purpose of the messages `TH_ACK` and `TH_ERROR`? Is MIT/LL anticipating that we'll do something in particular with either?  `TH_ACK` only contains a time stamp to indicate that everything seems fine, so that's kind of a no-op for us. If everything isn't fine, the spec says we'll be sent a `TH_ERROR` but that also that the TH can end the test arbitrarily soon after _sending_ the message, so even if we could try to recover (which we probably can't), we have no guarantee that we'll actually get the message before we get shut down.

* We generally don't check to see if the various JSON objects are well formatted, except for the parts we care about. So in `query_path`, `observe` and `start`, we don't check that we actually get something like `{"TIME" : TIME_ENCODING, "ARGUMENTS" : {}}` as the test action at all, because we don't need the time. In parsing the config file, we don't check for the absence of extra arguments. Is this the right approach?

***

* In the base case system (with no adaptation enabled) should we send a MISSION_ABORT status message if we determine that  the mission is not feasible? 

   * No.

* Are the "errors in the API" going to be corrected in a future version of the slides? Are there any errors discovered by other performers that we should know about.

* We're having trouble understanding your response to our first question. Perhaps it would be best for your to discuss this in person and talk about the state machine you have in your head that includes all of the status messages in their relevant contexts.