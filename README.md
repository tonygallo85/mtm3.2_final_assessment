# Final Reflection Essay

## Thesis: my answer
Before taking this module, understanding Software Engineering Technologies seemed to be a very complex and overwhelming topic. Now that I've taken it I can confirm that it is. But I also realize that not all terms, components and parts need to be completely understood nor do they need to be dissected all at the same time. Approaching problems with the correct tools and at the right moment is an incredibly useful skill I have acquired in this course. I have always seen myself as a link between the technical aspects of software and the solutions clients are looking for. These new pieces of knowledge make that clearer and give my contribution in the labor market a more defined place: coordination, operations and digital implementation roles.

This essay has three parts. First, two concepts from the class, MQTT and reliability, and where they fit in our group project [DAS](https://github.com/psystems-cmd/das). Second, how I am already applying them in a real personal project, which is where the real learning happens. And finally, what I still don't know and how that shapes my next professional steps.

## Learnings: where I learned it
While working on our group project [DAS](https://github.com/psystems-cmd/das), a speculation software that predicts electricity prices for trading purposes, I learned that it is not necessary to understand a whole system all at once, but rather to focus on what the next task requires and what its purpose is.

### MQTT
My part focused on data collection that follows an MQTT protocol, which is made of three components: a publisher, a broker and a subscriber, which in our project we called the "Listener". The Solar Equipment connects to a broker and publishes its readings through a channel called a  "topic". The broker then lets one or multiple subscribers receive these messages. 

We proposed JSON as the data format for these reading with fields such as power, reading time and device ID. Our subscriber would then save this data and add the date and time it was received. The learning in this process was that measuring data and receiving it are two different things which is why recording the reception time was important.

This raw data would then be used in the next component which another teammate was in charge of. Fully understanding my part and the type of data the next part of the process would need became my main focus. Not knowing completely how the data would be used afterwards did not represent an impediment. 

### Reliability
Any system should be designed to keep doing what is right, even when something fails. This is called reliability. One way to measure it is through availability: what percentage of uptime a system has. Each extra "nine" (99%, 99.9%, 99.99%) reduces downtime by about 10x. To decide which availability target a system should have, we will have to look at its failure cost. 

For DAS, a missed trade did not mean money loss, but an inaccurate one did. So, whenever there was no access to data, nothing would be traded. This is called failing safely. 

My initial understanding of reliability was related to medical emergencies resulting from downtime. When I analyzed another group's project, [PflegSolar](https://github.com/eliquaicoe/PflegSolar-/tree/c4e0ef47fbabf48d700edbb4ec28183fd28c17ef), for the midterm, I learned its relation to the business model and the actual cost of a failure. 

Keeping this in mind became essential in a personal side project, which I will touch upon in the next section.

## Applications: How I'm already applying it
I recently became interested in improving my German speaking level. I attended a Volkshochschule (VHS) in Berlin to get information about its German courses. I found myself caught up in a long, dated, confusing for non-German speakers and very manual process. This included printed lists with available courses which have a high risk of being outdated. So, I decided to work on a redesign project for a clearer, multilingual German course placement and registration process.

I have already conducted a few user interviews, created a designated GitHub repo and thought of a hybrid process: a website for a remote approach and an in-person assistance with the use of tablets for those who don't have access to digital tools. 

The printed lists could result in a reliability issue. [PflegSolar](https://github.com/eliquaicoe/PflegSolar-/tree/c4e0ef47fbabf48d700edbb4ec28183fd28c17ef) proposes a solution to a similar problem by showing the "last reading" with its time or marking it as "old". So in my design, lists can also show course details with the date and time they were last updated. A cost of failure would be a waste of time for people or missing a course registration because of lack of available spaces, even paying for a course at a level that doesn't match their language skills. Going hybrid also considers what happens when digital solutions don't help some people. 

My approach was first user interviews. In my next step I will create a cheap prototype. In this approach I am understanding before building. For this stage, GitHub is the correct tool to record the process. The real learning happened when I linked terms seen in class with a real project, where implications are real and I experienced these problems first hand.

## Limitations: What I still don't know
I can already explain what MQTT is and its uses, but actually writing the Listener code is something completely different. In order to actually start building a cheap prototype for my VHS project I would most likely have to rely on the use of AI. So, verifying that it is really working is something I would need to address myself.

In this personal project, my biggest unknown is how VHS records its student enrollments today. What I can focus on at this stage is creating a mental model of their current system before really proposing a solution.

[DAS](https://github.com/psystems-cmd/das) also had its limits: it remained at the design stage, with the message format still "to be confirmed" and was never tested with real data, so I don't know what would have failed in practice. Looking back, I would confirm the data format with the teammate who received my data much earlier. 

This doesn't worry me because it gives me the next learning steps I should follow at the moment I need them.

## Conclusion
I began this essay sharing that this subject seemed very overwhelming and I still stand by it. The difference is that now I know how to approach it: focus on the stage I am at and follow the steps that answer the immediate questions. 

I have also gained basic knowledge in Software Engineering. I have learned how to create mental models and to think about what happens when systems don't work the way they are supposed to. In coordination, operations and digital implementation roles, this means understanding what each part of the system needs from the next one, and asking what a failure would cost like I did with [PflegSolar](https://github.com/eliquaicoe/PflegSolar-/tree/c4e0ef47fbabf48d700edbb4ec28183fd28c17ef) and the VHS course list. This helps me become a better link between the technical side and what clients need. Now I know where to start.

## Links
- Group project repo (DAS): https://github.com/psystems-cmd/das

- Group project for the midterm analysis: (PflegSolar): https://github.com/eliquaicoe/PflegSolar-/tree/c4e0ef47fbabf48d700edbb4ec28183fd28c17ef
