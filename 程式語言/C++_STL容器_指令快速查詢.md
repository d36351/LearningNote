# C++ STL容器 指令快速查詢
## vector
```cpp
vector< typename > vectorName ;
//宣告

vectorName.size() ;
//返回 vectorName 大小

vectorName.begin() ;
vectorName.end() ;
//返回 vectorName 頭尾引用值

vectorName.push_back() ;
vectorName.pop_back() ; 
vectorName.push_front() ;
vectorName.pop_front() ;
//新增刪除 vectorName 頭尾

vectorName.at(i) ;
vectorName[i] ;
//返回 vectorName 序列i值 


//迭代
for(vector<typename>::iterator i=vectorName.begin();i!=vectorName.end();i++){}
for(typename it:vectorName){}
//從 vectorName.begin() 迭代至 vectorName.end() 

for(vector<typename>::reversr_iterator i=vectorName.rbegin();i!=vectorName.rend();i++){}
//從 vectorName.end() 迭代至 vectorName.begin() 
```
## stack
```cpp
stack< typename > stackName ;
//宣告

stackName.size() ;
//返回 stackName 大小

stackName.top() ;
//返回 stackName 頂部引用值

stackName.push() ;
stackName.pop() ; 
//新增刪除 stackName 頂部
```
## queue
```cpp
queue< typename > queueName ;
//宣告

queueName.size() ;
//返回 queueName 大小

queueName.front() ;
queueName.back() ;
//返回 queueName 頭尾引用值

queueName.push() ;
queueName.pop() ; 
//新增 queueName 尾,刪除頭

queueName.empty()
//若queueName為空? true:false
//迭代
for (auto i = queueName.front(); !queueName.empty(); queueName.pop()) {}
//從 queueName.front() 迭代至 queueName.back() 
```
## map/set
```cpp
set<typeName> setName ;
map<key_typeName,value_typeName> mapName;
//宣告

setName.insert(value);
mapName.insert({key,value});
//為setName, mapName 新增 value , pair(key,value) 
//亦可 mapName.insert(pairName) 當 typeid(pairName) == struct std::pair<key,value>

setName.erase(value);
mapName.erase(key);
//為setName, mapName 刪除 value , pair(key,value) 

setName.count(value);
mapName.count(key);
//查詢是否有對應值，並返回布林

for(map<key_typeName,value_typeName>::iterator i=mapName.begin();i!=mapName.end();i++){}
for(auto it:mapName){}

for(set<typeName>::iterator i=setName.begin();i!=setName.end();i++){}
for(auto it:setName){}
//迭代setName，mapName
```

## pair
```cpp
pair<typeName1,typeaName2> pairName;
malepair(value1,value2)
//宣告

pairName.first();
pairName.second();
//返回pairName value1 || value2 
```

