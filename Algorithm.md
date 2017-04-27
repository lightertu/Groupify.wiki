The algorithm of TeamDivider is based on time. We think the meeting time is the most important factor for a team. If a group team have no common meeting time, how can they share their thoughts? Skype and Slack may be alternative ways, but they are not perfect. Therefore, The principle of our algorithm is to make sure every group have at least one available meeting time.

In addition, our algorithm is greedy. That means that we don't compare all the grouping schemas to get the optimal one; but always group the people who have the least meeting time with others at each time. This makes sure that we will group the people with many meeting time at last, and the people with less meeting time can be grouped at first.


<img width="795" alt="success rate when freeTime = 25%" src="https://cloud.githubusercontent.com/assets/13021095/25496621/6e54433c-2b36-11e7-9c00-316b5ec40659.png">

<img width="776" alt="screen shot 2017-04-24 at 21 55 36" src="https://cloud.githubusercontent.com/assets/13021095/25496652/8ece1cf0-2b36-11e7-91b8-1834463de6ac.png">


