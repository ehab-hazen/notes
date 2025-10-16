```mermaid
stateDiagram-v2
	classDef DS fill:#ffb5c3,stroke:#333,stroke-width:2px # Data Structure
	class thread_map,infer_q,rq,mmc_crops,shared_mmc_map DS

	gst : GstStreamHandler

	pre : AlprYoltPreProcessor
	note right of pre
		Resize each frame to engine's dimensions and create a batch of *batch_size* frames in contigous memory
	end note

	state "TensorrtInfer" as trt
	note left of trt
		**[CopyDataToDevice]**: copy contiguous block of memory to GPU.
		**[GetInferResults]**: run inference, copy results to CPU, call post-processor and denormalize bounding boxes
	end note

	state "ALPRYoltPostProcessor" as alpr_post
	note right of alpr_post
		Parses engine outputs to a struct and applies thresholds. Thresholds are configured via config.yaml or env variables
	end note

	ocr : OcrTracker
	note right of ocr
		IF exact ocr match THEN add a detection, use frame with larger area frame, use higher confidence
		IF close match AND new confidence > match confidence THEN add detection, use frame with larger area, use higher confidence, ocr = new ocr, erase matched ocr
		IF close match AND new confidence <= match confidence THEN add detection, use frame with larger area, use higher confidence, ocr = matched ocr
		ELSE start tracking new ocr
	end note
	note right of ocr
		A track is consider finished if its ocr has not been detected in *track_deletion_time_ms*
	end note

	rp_get : ResultPublisher_GetData
	note right of rp_get
		For each OutputFrame: check null values, ocr score threshold and track validity
		and use best plate color, category and country
		and check suppression
	end note

	rp_pub : ResultPublisher_PublisherWorker

	mmc : MMCHandler
	note right of mmc
		Apply padding, run inference and parse engine outputs
	end note

	rq : request_queue_
	note left of rq
		capacity = 10
	end note
	mmc_crops : mmc_crops
	shared_mmc_map : shared_mmc_map

	model_color : ModelColorHandler

	rocketmq : RocketMQ
	note right of rocketmq
		[env]MQ_NAMESRV
		[env]MQ_TOPIC_NAME
	end note

	state "thread_map" as thread_map
	note right of thread_map
		*stream_count* instances of RequestQueue,
		capacity of each queue = 5.
		Note that RequestQueue drops the oldest frame in favor on the latest
	end note

	state "infer_q" as infer_q
	note left of infer_q : capacity = 2

	gst --> thread_map : InputFrame
	thread_map --> pre : InputFrames
	pre --> infer_q : PreProcessorData
	infer_q --> trt : PreProcessorData
	trt --> alpr_post : InferResult
	alpr_post --> trt : OutputData
	trt --> ocr : OutputFrame
	ocr --> rp_get : finished tracks
	rp_get --> rq : OutputFrames

	mmc --> model_color : make
	model_color --> mmc : model, random color, random confidence

	rq --> rp_pub
	rp_pub --> mmc_crops : crop
	mmc_crops --> mmc : crop
	mmc --> shared_mmc_map : MMCData
	shared_mmc_map --> rp_pub : find, get, remove
	rp_pub --> rocketmq : json

```