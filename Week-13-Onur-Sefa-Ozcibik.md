* I have resolved conflicts in the [pull request](https://github.com/bounswe/2021SpringGroup10/pull/226) arising with the new merge operations. After my teammate Berkay Demirtas approved the new funcntionalities, he merged the [branch](https://github.com/bounswe/2021SpringGroup10/tree/backend/endpoint/community_page/change_privacy) with the [develop](https://github.com/bounswe/2021SpringGroup10/tree/develop) branch. 

* Also, I have relosved conflicts in the [pull request](https://github.com/bounswe/2021SpringGroup10/pull/228). These conflicts was arised becaused of the last [merge operation](https://github.com/bounswe/2021SpringGroup10/pull/226). After Berkay Demirtas's suggestion to resolve them, I have merged the [branch](https://github.com/bounswe/2021SpringGroup10/tree/backend/endpoint/community_page/ban_unban) with the [develop](https://github.com/bounswe/2021SpringGroup10/tree/develop) branch which is the Purbee's main branch.

* Tested the functionalities of the accepting and rejecting a subscription request from the community admin locally. After deciding this branch can be merged, I have merged [branch](backend/endpoint/community_page/handle_request) and develop locally to avoid web user face conflict operations. After handling conflict I have pushed another commit to the branch. After that, I have created [pull request](https://github.com/bounswe/2021SpringGroup10/pull/235), and my teammates Berkay Demirtas and Ekin Gungor reviewed the functionalities implemented. So that, I have merged it with the develop branch.

* Tested the functionalities of the admin related operations in the community page. Now, an admin or community creator able to make a new community admins or remove the previous ones via the additional endpoints created in the [branch](backend/endpoint/community_page/handle_admin). I have tested the endpoints locally. I have created a [pull request](https://github.com/bounswe/2021SpringGroup10/pull/236).

* I have created comments and discussions collections in the mongoDB. The related issue is [here](https://github.com/bounswe/2021SpringGroup10/issues/238)

* I have created comments.py and discussion.py and related functionalities are added. The functionalities are connected to database and the only needing part is adding related endpoints to them. After that, revision will be held to inspect the parallallity with the project design. The related issue is [here](https://github.com/bounswe/2021SpringGroup10/issues/237) and the branch is backend/endpoint/discussion_comment

* I have attended to the meeting at 28.12.2021

* Created MongoDB database to handle test operation without harming the production data as stated in the issue #245. Also, I have cleared MongoDB collections in some level.

* I have created a scenario for the unit tests of the community page. Which shows the sequence of the operation in detail. Other than the shared sequence of requests, another unsuccessful cases will be tested.[issue](https://github.com/bounswe/2021SpringGroup10/issues/184)

* I have implemented test case according to the created scenario in the issue #184. After the implementation, I run the tests locally and found out some minor bugs. I have fixed and created [pull request](https://github.com/bounswe/2021SpringGroup10/pull/251) afterwards. 

* I have created docker image of the latest version of the backend with the name cmpegroup10/purbee:v0.3.1. This version is probabely the last version before the milestone version. I have deployed the image to the EC2 machine to serve the created endpoints to our team.

* I have attented to backend team meeting at 02.01.2022. I took the [meeting notes](https://github.com/bounswe/2021SpringGroup10/wiki/Backend-Meeting-2022-01-02).

* I have inspected pull requests related to backend implementations. 
   * [#248](https://github.com/bounswe/2021SpringGroup10/pull/248) For this pull request, I have created commit and reviewed the afterwards implementations.
   * [#247](https://github.com/bounswe/2021SpringGroup10/pull/247) I have inspected the implementation. I was aware of the some issues mentioned in the branch because of the communication inside the backend team. I observed that these issues are handled via this pull request
   * [#227](https://github.com/bounswe/2021SpringGroup10/pull/227) I have inspected the changes in the branch. I detected some erroneous parts and advised to change them. After the correct implementation I reviewed it again.