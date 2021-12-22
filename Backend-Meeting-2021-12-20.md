# Meeting 2021/12/20 16.00-17.17
**Participants:** Onur Sefa Ozcibik, Berkay Demirtas  
**Team:** Backend  
**Subject:** Planning of next work  

	1-> Clearing MongoDB collections			assignee: Onur Sefa Ozcibik
		There are lots of garbage data produced from the before tasks. Sake of the project as a whole, these unneccassary data should be remowed

	2-> Creating new MongoDB collections		assignee: Onur Sefa Ozcibik
		As we planned, there will be a new endpoints. These endpoints will use different kinds of information then the previous subjects. Additional class structures needs to be in te database with collections isolated for themselves.
		After update there will be collections named as:
			- communities (old)
			- nextIds (old)
			- post_types (old)
			- posts (old)
			- registered_users (old)
			- comments (new)
			- disscussions (new)

	3-> Preparation of mock data in database	assignee: Separate
		To be able to test search, advanced search, and other fields, new data should be prepared and presented. These data will allow both backend and other teams to be able to test their functionalities

	4-> Documentation of the meeting results	assignee: Onur Sefa Ozcibik
		The gathered information in this meeting should be prepared in structured format. This will enable us to show who will be doing which functionality. 

	5-> FEED									assignee: Berkay Demirtas
		Preperation of the needed endpoints related to Feed page. Users should be reach to post in their Feed page. This page will show user's subscribed communities' posts in cronological order. Backend will get all the post id's from the communities and sort them in a cronological order. After that, backend will send this list to the frontend and mobile.

	6-> DISCUSSION 								assignee: Onur Sefa Ozcibik
		Preperation of the needed endpoint related to disscussions. Discussion is a list which can be connected to a post or a comment. Discussion will hold comment ids related to the connected post or comment. This strategy will allow users to create tree manner comment structure.

	7-> COMMENT 								assignee: Onur Sefa Ozcibik
		Comment ids will be hold in the discussion lists. Comments will take plain texts. A comment should be likable and commentable. 

	8-> BASIC SEARCH							assignee: Berkay Demirtas
		This search mechanism is related to the feed page. A user shall search another users or communities via keywords. (Searching posts is optional)

	9-> ADVANCED SEARCH 						assignee: Partial
		This search mechanism is related to the community page. 
		9.1-> Specific post types will be provided by user and backend will return posts using the spesified post types.	assignee: Ekin Gungor
		9.2-> A post should be searchable via post field value. A user will be able to give more than one constraints. And these constraints will be applied in a logical AND manner. If a user wants to use OR mechanism between some constraints, frontend or mobile will provide these constraints seperatly and they merge the resulting post id lists into one to apply logical OR mechanism. (OR mechanism is optional)
			9.2.1-> Plain Text: Posts which include given keywords in their plain text field.
			9.2.2-> Date Time: Posts which are previous, later, or at that time specified by the user.
			9.2.3-> Location: Posts which their coordinate is in the range of the given coordinate and radius.
			9.2.4-> Price: Posts which indicate a price which might be cheaper, more expensive, or exactly given level by the user.
			9.2.5-> Participation: Decided not to be implemented because of the design choices.
			9.2.6-> Document: Decided not to be implemented because of the design choices.
			9.2.7-> Photo: Decided not to be implemented because of the design choices.
			9.2.8-> Poll: Optional, a user may search posts with the poll percentage results.
		9.3-> A user shall be able to view posts which are posted by the specified user in the given community.	assignee: Ekin Gungor