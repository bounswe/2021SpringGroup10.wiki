# Meeting #13

## **Information**
**Date:** 28.04.2021  
**Time:** 20:30  
**Location:** Discord

## **Participants**
| Name     | Present          |
| -------- | -------------- |
| Safa Burak Altunel | ❌ |
| Onur Sefa Özçıbık | :heavy_check_mark: |
| Ekrem Gezgen | :heavy_check_mark: |
| Ekin Güngör | :heavy_check_mark: |
| Gökberk Yılmaz | :heavy_check_mark: |
| Gülşah Çilingiroğlu | :heavy_check_mark: |
| Berkay Demirtaş | :heavy_check_mark: |
| Enes Aydoğduoğlu | :heavy_check_mark: |
| Taha Kalkanlı | :heavy_check_mark: |

## **Agenda**
* Reviewing the class diagram.

## **Decisions Taken**
0. These decisions are about the class diagram.
1. Direct message list will be another field of Registered User class.
2. Community Id will be another field of Community class.
3. postInCommunity method name will be changed to createPost in Registered User class.
4. postInCommunity method will be in Post class and it will take Community Id as parameter.
5. createCommunity method will be deleted in Registered User class.
6. Search Options class will be renamed to Search Handler.
7. editSearchHandler method in Registered User class will take one additional parameter of Search Options object.
8. Search Handler class will have another method named "search()".
9. There will be composition relation between Comment and Registered User classes.
10. There will be a method named appendToDiscussion in Comment class and it will take a parameter of Post Id.
## **Action Items**
| Person     | Task        | Due Date |
| ---------- | ----------- | -------- |
| Berkay | Item 1-2 in decisions list | 30.04.2021 |
| Onur Sefa | Item 3-4 in decisions list | 30.04.2021 |
| Gülşah | Item 5 in decisions list | 30.04.2021 |
| Enes | Item 6-8 in decisions list | 30.04.2021 |
| Ekin | Item 9-10 in decisions list | 30.04.2021 |