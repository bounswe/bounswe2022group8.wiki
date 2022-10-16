## Meeting Agenda
Here you can add topics you want discussed in the next general group meeting.
* A review of the project plan.
* Possibility of migrating the project plan to [ganttproject](https://www.ganttproject.biz/).
* A comprehensive review of requirements.
* A brief discussion about branch naming conventions.
   * To put it simply, it should be something like this: Let's say there is an issue named BE-13 (13th issue belonging to Backend team). Then the related branch name should be in this format: `feature/BE-13`.  First part indicates the purpose of the branch. It can be `test`, `bugfix`, `hotfix` and `feature`. `feature` simply stands for the implementation of anything new. `bugfix` is used for fix of a bug (not too small). `hotfix` is again used for bugs, but this time you just change 1-2 line of codes. `test` stands for branches we opened for testing, they are not really important and probably won't be merged to master. I think it's good to have such practices (in the previous semester we put very weird names :D this time let's have a convention)
* Selection of team leaders and their rights/responsibilities.
* Since a majority of (maybe all, idk) APIs and models are implemented by backend, I believe we should add one more team member to backend so that it becomes 5-3-3. If a team is overwhelmed by the amount of work they have to do, we can switch from one team to another for help. But I believe it's better to start with 5-3-3.




## CMPE451
Here you can find our questions related to the requirement elicitations and answers. Dont forget to add any extra questions you might have! 
#### 1. What are the specifications of the annotation that we are required to follow?
> Answer

## CMPE352

#### 1. Are users allowed to create new tags?
> Yes, users shall be allowed to create new tags provided that they exceed a certain level. Tags should be case insensitive.
#### 2. What is the difference between _level_ and _popularity_ metrics?
> Purpose of the _level_ system is to encourage people to interact with the community. _Level_ of a user can be calculated based on the _interaction_ within the community. _Interaction_ will be measured according to the _number of artworks_ he shared and _number of comments_ he made. On the other hand, _popularity_ is evaluated when a user wants to have its account verified. Only the users who meet the _level_ criteria can apply for the verified accounts. _Popularity_ can be calculated based on the _number of comments_ on your art items, _number of copyrighted art items_, _number of followers_, _number of exhibitions_ participated.
#### 3. Is this a nonprofit application? Should we aim to make money from this application?
> We aim to create a nonprofit art community platform. Features like premium membership are not appropriate. 
#### 4. How should we deal with a selling operation?
> This platform serves as an intermediary between the seller and the buyer. Application shouldn't deal with money transaction.
#### 5. What should be the basic functionalities of selling an item?
> When an artist intends to sell his art item, system checks if he satisfies the preconditions such as a certain level of _popularity_. Artist should specify a duration for the bidding. Offers should also be provided with a duration. If artist accepts an offer within the given time, item is marked as "sold out" in the artist's archive. Purpose of this action is to boost the popularity of the artist. 
#### 6. How should be the forum implemented?
> Forum can be implemented as a separate page. Comments on an art item, profile or a exhibition can also be considered as a forum for the simplicity. Core purpose of having a forum is to increase interactivity and discussion on art items, artists and art related topics.
#### 7. What should be the basic functionalities of an exhibition?
> An exhibition can be published as online or offline. Any user on the system can be added as a collaborator and he should receive an invitation before becoming a collaborator. Art items can be uploaded or taken from the archive of the collaborators. It should be a 2D sequential gallery in which collaborators show their artworks. An art item cannot be posted on the gallery unless each collaborator reviews it and confirms its exhibition. There can be also different procedures for reviews such as waiting for only the approval of the organizer of the exhibition or waiting for a certain number of approvals based on the number of collaborators rather than waiting for approval of each collaborator. 
#### 8. How one should search for an item?
> Search can be made based on a _tag_, _title of the art item_, _name of the artist_, _type of the artwork_ and _description_. Text-based search should be implemented.
#### 9. Are we going to put a storage limit for the art items?
> Yes, application shall set a storage limit for each user as a nonfunctional requirement in order to avoid problems that can be caused by storage restrictions. Storage limits may be extended as level of the user increases, or it may be fixed.
#### 10. Are there any penalty for copying art items?
> Copyright Privacy procedure can be implemented as follows. If a user thinks there is a copyright infringement, he can submit a ticket about it to the system. If system detects a copyright infringement based on the rules specified under the Copyright Policy section, it deletes the related content and sends a warning to the related user. If such actions are repeated more than a certain limit by the same user, then system may block the user.
#### 11. Can artworks be private?
> Yes, a user may prefer sharing his artwork in private mode, meaning that only his followers can see that item. It may encourage others to follow the related user. However, private functionality shouldn't be provided for the artworks shared in an exhibition. All artworks shared within an exhibition must be publicly visible.
