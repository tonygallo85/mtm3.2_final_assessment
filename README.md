# Final Reflection Essay

## Thesis: my answer
Before taking this module, understanding Software Engineering Technologies seemed to be a very complex and overwhelming topic. Now that I've taken it I can confirm that it is. But I also realize that not all terms, components and parts need to be completely understood nor do they need to be dissected all at the same time. Approaching problems and solving them in the appropriate way, with the correct tools and at the right moment, is an incredibly useful skill I have acquired in this course. I have always seen myself as a link between the technical aspects of software and the solutions clients are looking for. Now, more than ever, these new pieces of knowledge make that clearer and give my contribution in the labor market a more defined place such as coordination, operations and digital implementation departments.

In this essay I will explain these takeaways by linking three different parts. First, the specific learnings from the class and where they fit in our group project DAS. Second, how I am already applying some of these learnings in real personal projects, which is where the real learning happens. And finally, how I am approaching my next professional steps.

## Learnings: where I learned it
While working on our group project DAS, a speculation software that predicts electricity prices for trading purposes, I learned that it is not necessary to understand a whole system all at once but rather focus on what the next task is, what it requires, what its purpose is, and how you can approach it.

### MQTT
My part focused on data collection that follows an MQTT protocol, which is made of three components: a publisher, a broker and a subscriber, referred to in our project as the "Listener". The Solar Equipment can connect to a broker and publish its readings through a channel, referred to as "topics". The broker then lets one or multiple subscribers subscribe to these channels and receive the messages. 

In our project the Solar Equipment would publish their readings and we proposed JSON as the data format with fields such as power, reading date and time, and device ID. Our subscriber would then save this data and add fields such as date and time received. The learning in this process was that measuring data and receiving it are two different things which is why adding fields such as date and time received became important to provide accurate information.

This raw data would then be used in the next component another teammate was in charge of. Fully understanding my part, what was needed of me and the type of data the next part of the process would need became my main focus. At this point, not knowing completely how the data would be used afterwards did not represent an impediment. 

### Reliability

Any system should be designed to keep doing what is right, even when it is down. This is called Reliabilty. One way to measure it is through availability: what percentage of uptime a system has. This is measured in "nines" (99% = two nines, 99.9% = three nines, etc). Each nine reducing is downtime by about 10x (8.8 hours, 53 minutes per year, etc). To decide which reliability percentage a system will consist of depends on its failure cost, what it actually means for the system to be offline, what its implications are. 

For DAS, a missed trade did not mean money loss, but an inaccurate one did. So, whenever there was no access to data, nothing would be traded. This results in failing safely. 

When learning about reliability my initial understanding was more related to medical emergencies resulting of any downtime in systems. When given the task to analyze another group's project, PlegSolar, I learned its relation to the actual business model and implications in actual costs. 

Keeping this in mind was essential to a personal side project Volkshochschule (VHS), which I will touch upon in the next section.

## Applications: How I'm already applying it
In this section I will try to link things learned in class to a personal project I started on the side.

## Limitations: What I still don't know
In this section I'd like to cover what I still need to learn, what I'd do differently, or what limitations I see.

## Conclusion
In this section I'd like to go back to the opening thesis, and link it to some findings

## Links
Group project repo (DAS): https://github.com/psystems-cmd/das