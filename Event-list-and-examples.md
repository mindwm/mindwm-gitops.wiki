type: iodocument

```
☁️  cloudevents.Event
Context Attributes,              
  specversion: 1.0   
  type: iodocument               
  source: mindwm.bebebeko.mcmp6.tmux.L3RtcC90bXV4LTkyOTYwMDAwNS9kZWZhdWx0LDE2MzczOTQsMA==.505eec90-266c-11ef-bc96-2fde980ed4b5.0.0.iodocument
  subject: mindwm.bebebeko.mcmp6.tmux.L3RtcC90bXV4LTkyOTYwMDAwNS9kZWZhdWx0LDE2MzczOTQsMA==.505eec90-266c-11ef-bc96-2fde980ed4b5.0.0.iodocument
  id: dcb8deaf-8f00-4b77-a8f2-77ec7d20a429
  datacontenttype: application/json
Extensions,                        
  knativearrivaltime: 2024-06-11T17:05:55.724599568Z
Data,                                                                                       
  {                                                                                         
    "iodocument": {                                                                                                                                                                     
      "ps1": "bebebeko@mcmp6:~/poc-mindwm-dev$",
      "input": "uptime",
      "output": "\n17:05:52 up 1 day, 23:03,  2 users,  load average: 1.23, 1.71, 2.16\n",                                                                                              
      "full_cmd": "uptime"                                                                  
    }                               
  }                                  
```
source: graph.node

subjection: {{ NODE LABEL(s) delimited by , }}

type: created
```
  cloudevents.Event                                                                                                                                                                                                                                                                                     [52/1429]
Context Attributes,                                                                                                                                                                     
  specversion: 1.0                                                                                                                                                                      
  type: created                                                                                                                                                                         
  source: graph.node             
  subject: IoDocument
  id: 3845ddf1-bb5d-42c0-ba04-e1c1b87db84e
  time: 2024-06-11T17:06:00Z              
  datacontenttype: application/json
Extensions,                        
  knativearrivaltime: 2024-06-11T17:06:00.446367193Z                                                              
  traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
  tracestate: rojo=00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01,congo=lZWRzIHRoNhcm5hbCBwbGVhc3VyZS4
Data,                                                                                                                                                                                   
  {  
    "headers": {},
    "message_key": "\"45-0\"",
    "meta": {                 
      "operation": "created",
      "source": {            
        "hostname": "team-a-neo4j-0"                     
      },                                                 
      "timestamp": 1718125560033,                        
      "txEventId": 0,                                    
      "txEventsCount": 1,                                
      "txId": 45,                                                
      "username": "neo4j"                                        
    },                                                           
    "offset": 9,                                                            
    "partition": 0,                                                         
    "payload": {                                                            
      "after": {                                                            
        "labels": [                                                         
          "IoDocument"                                                      
        ],                                                                  
        "properties": {                                                     
          "output": "\n17:05:52 up 1 day, 23:03,  2 users,  load average: 1.23, 1.71, 2.16\n",                                                           
          "ps1": "bebebeko@mcmp6:~/poc-mindwm-dev$",                                                                                                     
          "time": 1718125560.028501,                                        
          "user_input": "uptime",                                           
          "uuid": "dcb8deaf-8f00-4b77-a8f2-77ec7d20a429"                                                                                                 
        }                                                                   
      },                                                                    
      "before": "",                                                         
      "id": "9",                                                            
      "type": "node"                                                        
    },                                                                      
    "schema": {                                                             
      "constraints": {},                                                    
      "properties": {                                                       
        "output": "String",                                                 
        "ps1": "String",                                                    
        "time": "Double",                                                   
        "user_input": "String",                                             
        "uuid": "String"                                                    
      }                                                                     
    },                                                                      
    "source_type": "kafka",                                                 
    "timestamp": "2024-06-11T17:06:00.428Z",                                
    "topic": "team-a-cdc-topic"                                             
  }                                                                         
```

source: graph.relationship

subject: {{ RELATIONSHIP_LABEL }}

type: created

```
  cloudevents.Event
Context Attributes,
  specversion: 1.0
  type: created
  source: graph.relationship
  subject: HAS_IO_DOCUMENT
  id: 9f1462e4-9fd4-44f4-9169-d554fba50e85
  time: 2024-06-11T17:06:00Z
  datacontenttype: application/json
Extensions,
  knativearrivaltime: 2024-06-11T17:06:00.552605709Z
  traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
  tracestate: rojo=00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01,congo=lZWRzIHRoNhcm5hbCBwbGVhc3VyZS4
Data,
  {
    "headers": {},
    "message_key": "\"46-0\"",
    "meta": {
      "operation": "created",
      "source": {
        "hostname": "team-a-neo4j-0"
      },
      "timestamp": 1718125560435,
      "txEventId": 0,
      "txEventsCount": 1,
      "txId": 46,
      "username": "neo4j"
    },
    "offset": 10,
    "partition": 0,
    "payload": {
      "after": {
        "properties": {}
      },
      "before": "",
      "end": {
        "id": "9",
        "ids": {},
        "labels": [
          "IoDocument"
        ]
      },
      "id": "8",
      "label": "HAS_IO_DOCUMENT",
      "start": {
        "id": "4",
        "ids": {},
        "labels": [
          "TmuxPane"
        ]
      },
      "type": "relationship"
    },
    "schema": {
      "constraints": {},
      "properties": {}
    },
    "source_type": "kafka",
    "timestamp": "2024-06-11T17:06:00.438Z",
    "topic": "team-a-cdc-topic"
  }
```