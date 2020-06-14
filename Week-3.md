# Week-3 (01/06/2020 – 07/06/2020)
## Tuesday (01/06/2020)
* Trained the YOLO using the new data. The final avg loss was 0.7 after which it stayed constant for one hour, so I stopped the training. The new wights are working better with threshold of 0.4
* Now the main task is to see which topics I need to subscribe in the lane following to control the speed accordingly.
* The topic that I need are: 
1. found_object 
2. boundingboxes

## Wednesday (02/06/2020)
* Subscribe to both the topic in the lane following.
* Count subscriber

`self.image_darknet_count = rospy.Subscriber('/darknet_ros/found_object', ObjectCount, self.count_callback)`
* Bounding boxes subscriber

`self.bounding_boxes = rospy.Subscriber('/darknet_ros/bounding_boxes', BoundingBoxes, self.bb_callback)`

* 