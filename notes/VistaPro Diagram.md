
```mermaid
stateDiagram-v2
	classDef DS fill:#ffb5c3,stroke:#333,stroke-width:2px # Data Structure
	classDef ES fill:#d5d8db,stroke:#333,stroke-width:2px # External System
	class ce,iq,sq,tq,track,rq DS
	class fs,db,mb ES

	mvsh : MatrixVisionStreamHandler
	ce : cache_evidence
	ii : InferenceInput
	iq : inference_queue
	state "TensorrtInfer::CopyDataToDevice" as tic
	sq : signal_queue_
	state "TensorrtInfer::DoInfer" as tii
	sspp : SpotSpeedPostProcessor
	tq : tracker_queue_
	t : tracker
	tt : tracking
	track : Track
	iout : IoUTracker
	bet : BirdEyeTracker
	lprt : LPRTracker
	sbmp : SeatbeltMobilePhone
	ffalpr : FreeFlowAlpr
	se : SpeedEstimator
	pub : Publisher
	rq : request_queue_
	hzpub : HazenPublisher
	fs : filesystem
	db : sqlite3
	evdb : EventDatabase
	dbpub : DatabasePublisher
	mqtt : MqttClient
	mb : MQTT
	
	mvsh --> ce : copy of "bayer" frame
	ce --> ii : latest frame
	ii --> iq : InputFrame, cvMat (rgb)
	iq --> tic : oldest pair
	tic --> sq : copied frame metadata
	sq --> tii : oldest metadata
	tii --> sspp : InferResult
	sspp --> tii : OutputData
	tii --> tq : OutputData
	tq --> t : OutputData with most detections
	t --> tt : TrackerInput
	tt --> track : add detection
	iout --> track : cost
	bet --> track : cost
	lprt --> track : cost
	tt --> sbmp : active tracks
	tt --> ffalpr : active tracks
	tt --> se : active tracks
	sbmp --> pub : ResultPublisherData
	ffalpr --> pub : ResultPublisherData
	se --> pub : ResultPublisherData
	pub --> rq : ResultPublisherData
	rq --> pub : oldest data
	pub --> hzpub : oldest data
	hzpub --> fs : json
	hzpub --> evdb : metadata
	evdb --> db : query
	evdb --> dbpub : EventDatas
	dbpub --> evdb : delete published or failed events
	dbpub --> mqtt : message string
	mqtt --> mb : mqtt_message_ptr
	
	note right of ce
		Drops oldest frame
		capacity=300
	end note
	note left of iq
		Drops oldest pair
		capacity=5
	end note
	note right of sq
		Blocks if full
		capacity=1
	end note
	note left of tq
		Blocks if full
		Throws if blocked for 500ms
		capacity=30
	end note
	note right of rq
		Drops oldest data
		capacity=120
	end note
	note left of iout
		Uses Kalman filter for prediction and correction
		Cost is a vector containing the IoU of the bbox of each detection with the current estimate
		Current estimate is a 4x1 vector (rectangle)
	end note
	note left of bet
		Uses a separate Kalman filter for each of the four keypoints
		Cost is a vector containing the IoU of the keypoints of each detection with the current estimate
		Current estimate is a 4x2 matrix (quadrilateral)
	end note
	note right of lprt
		Cost is a vector containing the similarity of the OCR of each detection with the current estimate
		Current estimate is a string (OCR)
	end note
	note right of track
		When a detection is added: updates internal trackers, its own ocr, class, category and their respective confidence values, and sbmp classes and their confidence values
		Cost is a 3xN matrix, where N is the number of detections. The three rows contain iou, brid-eye and lpr tracker's costs respectively.
	end note
	note right of sbmp
		When tracks are updated: iterate over all active tracks, check validity, direction and suppresion. If any violation is found 
		Inference model assigns a seatbelt or mobilephone violation class to each detection.
		A track is considered valid if it has atleast as many detections as config[tracker_sigma_len].
		A track is considered active if it was last updated more than config[tracker_sigma_p]/2 milliseconds ago.
	end note
	note left of ffalpr
		When tracks are updated: sets the alpr event completion flag for active tracks if the track has 2 or more frames and the line between the two keypoints (one from each of the two latest frames chosed based on track's direction) cross snap_line1
	end note
	note left of se
		When tracks are updated: sets the speed event completion flag for all tracks individually if it crossed line1, line2, snap_lin1 and snap_lin2 and sets snap1 and snap2 indices.
		Then it updates speed of an individual tracka if there are enough violation frames, the tracks speed event is completed but not published. Then publishes a violation event if the speed is greater than config[speed_limit]
		snap1 and snap2 indices are frame indices when the vehicle crossed the respective line. line1, line2, snap_line1 and snap_line2 are read from config.
	end note
	note right of dbpub
		Constantly reads events from EventDatabase and publishes them using a local MqttClient instance. It also constantly cleans up published or failed events, both from database and the filesystem.
	end note
```