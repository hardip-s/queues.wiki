## Lombok Setup Eclipse/STS.

https://stackoverflow.com/questions/11803948/lombok-is-not-generating-getter-and-setter/11807022#11807022


Pageable limit = PageRequest.of(0,10);
return repository.findall(limit);

### 23/08/2021 files changes on branch main
1. AEDataRepository added the custom query  - getIncompleteQueue() method
2. AEDataService - updated to call the getIncompleteQueue() method