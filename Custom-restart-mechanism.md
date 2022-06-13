This node contains a very basic restart mechanism out of the box:

![image](https://user-images.githubusercontent.com/14224149/173192829-497979ad-03b9-45cb-b8c7-52a7674b55a1.png)

It simply will try to start the stream again after the specified number of seconds, every time the stream has stopped.  Which will do in a lot of cases.

However you might have some more advanced needs, in which you want to setup your own retry mechanism based on your own logic.  In this tutorial we will explain how to implement something like that in your Node-RED flow.

The example restart flow:

![image](https://user-images.githubusercontent.com/14224149/173192772-724c2bc1-bd56-484c-ae20-b6cebbf45125.png)
```
[{"id":"8ce2ce2d573db80b","type":"inject","z":"d9e13201faaf6e32","name":"start ffmpeg process","props":[{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"start","x":870,"y":440,"wires":[["285176a3a04ad5c7"]]},{"id":"285176a3a04ad5c7","type":"rtsp-client","z":"d9e13201faaf6e32","name":"","ffmpegPath":"ffmpeg.exe","rtspUrl":"rtsp://rtsp.stream/pattern","statisticsPeriod":"4","restartPeriod":"","autoStart":"disable","videoCodec":"libx264","videoFrameRate":"12","videoWidth":"320","videoHeight":"240","videoQuality":"","minFragDuration":"","audioCodec":"aac","audioSampleRate":"","audioBitRate":"","transportProtocol":"udp","imageSource":"i_frames","imageFrameRate":"","imageWidth":"","imageHeight":"","socketTimeout":"","maximumDelay":"","socketBufferSize":"","reorderQueueSize":"","credentials":{},"x":1070,"y":500,"wires":[[],["fc010c19d3566511"],[],[]]},{"id":"e2606e880bc8bb6a","type":"link out","z":"d9e13201faaf6e32","name":"stream stopped","mode":"link","links":["ce0c56b7912c0226"],"x":1520,"y":540,"wires":[],"l":true},{"id":"ce0c56b7912c0226","type":"link in","z":"d9e13201faaf6e32","name":"stream stopped","links":["e2606e880bc8bb6a"],"x":480,"y":540,"wires":[["2eee084ae3c10218"]],"l":true},{"id":"fc010c19d3566511","type":"switch","z":"d9e13201faaf6e32","name":"pass 'stopped' event","property":"topic","propertyType":"msg","rules":[{"t":"eq","v":"stopped","vt":"str"}],"checkall":"true","repair":false,"outputs":1,"x":1300,"y":540,"wires":[["e2606e880bc8bb6a"]]},{"id":"2eee084ae3c10218","type":"delay","z":"d9e13201faaf6e32","name":"wait 5 seconds","pauseType":"delay","timeout":"5","timeoutUnits":"seconds","rate":"1","nbRateUnits":"1","rateUnits":"second","randomFirst":"1","randomLast":"5","randomUnits":"seconds","drop":false,"allowrate":false,"outputs":1,"x":680,"y":540,"wires":[["9080a5b0edd83d37"]]},{"id":"9080a5b0edd83d37","type":"change","z":"d9e13201faaf6e32","name":"Set topic 'start'","rules":[{"t":"set","p":"topic","pt":"msg","to":"start","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":880,"y":540,"wires":[["285176a3a04ad5c7"]]},{"id":"deff9a15d7e5b83d","type":"inject","z":"d9e13201faaf6e32","name":"stop ffmpeg process","props":[{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"stop","x":870,"y":480,"wires":[["285176a3a04ad5c7"]]}]
```

1. We start the stream by injecting a 'start' message.

2. The RTSP node will start a stream via FFmpeg, but suppose something goes wrong after a while and the stream stops.  So this node will send an output message with topic *"stopped"*.

3. The switch node will only pass through the messages with topic *"stopped"*, since we don't bother about all other status messages.

4. We use a Link-Out node to avoid wire crossins, when we go from the right of the flow editor to the left.

5. The Link-In node will receive the output message and pass it through.

6. A delay node will be used to delay the message with 5 seconds.  Because that is part of this example's restart logic: wait 5 seconds before restarting the stopped stream.

7. After 5 seconds, using a Change node the topic is changed (from *"stopped"*) to *"start"*, and injected into the RTSP node.

This way the RTSP stream will be (re)started 5 seconds after it had stopped.

Of course lots of other restart mechanisms can be invented and implemented.  But that is outside the scope of tutorial...
Just use your imagination ;-)