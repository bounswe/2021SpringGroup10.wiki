# Meeting 2022/01/02 13.00-14.37

**Participants:** Onur Sefa Ozcibik, Ekin Gungor, Berkay Demirtas    
**Team:** Backend   
**Subject:** Unittests, API Gateway, Post-Post Type-Community-Discussion relation   

### Unittests   
This was the starting point of our unittest implementation. We were focussed to implement every aspect of the project. Because of the little time we left, we decided to start implementing unittests. Onur Sefa showed implementation made by himself. He asked for opinions and suggested using different databases for test cases and produced application. TO do so, he introduced another header with the key 'env' and value 'test' to point which database should be used.

### API Gateway
Onur Sefa was transferring the EC2 endpoints to the API Gateway. However, the endpoint count increased with huge amount and he suggested transfering endpoints splitted regarding to the assigned person. He showed how to use this technology.

### Post-Post Type-Community-Discussion relation
The mentione classes are connected deeply. Berkay suggested some needed improvements on the post and post type classes and ekin implemented them. Also Onur Sefa suggested to implement discussion related minimal functionalities in the posts. After that Ekin implemented them too. Also Ekin implemented community functionalities related to some aspects of the posts and post types.

 