## Lombok Setup Eclipse/STS.

https://stackoverflow.com/questions/11803948/lombok-is-not-generating-getter-and-setter/11807022#11807022


Pageable limit = PageRequest.of(0,10);
return repository.findall(limit);

### 23/08/2021 files changes on branch main
1. AEDataRepository added the custom query  - getIncompleteQueue() method
2. AEDataService - updated to call the getIncompleteQueue() method

### 24/08/2021 added High Level design doc to the source.
Branch main : https://github.com/hardip-s/queues/blob/main/High%20Level%20Design.docx

### 24/08/2021 added ER Diagram to the source.
Branch main : https://github.com/hardip-s/queues/blob/main/Database%20ER%20diagram.pdf

### multiple data source 
https://mmafrar.medium.com/configuring-multiple-data-sources-with-spring-boot-2-and-spring-data-jpa-8e236844e80f
https://stackoverflow.com/questions/45663025/spring-data-jpa-multiple-enablejparepositories

### queries 
CREATE TABLE user_assignment (
    userid Varchar2(50) NOT NULL,
    docid Varchar2(50) NOT NULL,
    assigned_by Varchar2(50) NOT NULL , 
    assignment_dt DATE NOT NULL,
    PRIMARY KEY(userid,docid)
    CONSTRAINT fk_user_assignment_docid  FOREIGN KEY (docid)  REFERENCES ae_dt1 (docid) 
 );

CREATE TABLE user_assignment_history (
    userid Varchar2(50) NOT NULL,
    docid Varchar2(50) NOT NULL,
    assigned_by Varchar2(50) NOT NULL , 
    assignment_dt DATE NOT NULL
 );