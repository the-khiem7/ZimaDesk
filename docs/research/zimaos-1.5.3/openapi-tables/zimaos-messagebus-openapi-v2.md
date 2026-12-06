BASE_PATH=/v2/message_bus
| POST | `/action/{source_id}/{name}` | triggerAction | ActionMethodsApi |  |  | Authorization(header) | Trigger an action |
| GET | `/action_type/{source_id}/{name}` | getActionType | ActionTypeMethodsApi |  |  | Authorization(header) | Get an action type by source ID and name |
| GET | `/action_type` | getActionTypes | ActionTypeMethodsApi |  |  | Authorization(header) | List action types |
| GET | `/action_type/{source_id}` | getActionTypesBySourceID | ActionTypeMethodsApi |  |  | Authorization(header) | Get action types by source ID |
| POST | `/action_type` | registerActionTypes | ActionTypeMethodsApi |  |  | Authorization(header) | Register one or more action types |
| POST | `/socket.io/` | pollSIO2 | DefaultApi |  |  | Authorization(header) | Poll events and actions (SocketIO) |
| GET | `/socket.io/` | subscribeSIO2 | DefaultApi |  |  | Authorization(header) | Subscribe to events and actions (SocketIO) |
| POST | `/event/{source_id}/{name}` | publishEvent | EventMethodsApi |  |  | Authorization(header) | Publish an event |
| GET | `/event_type/{source_id}/{name}` | getEventType | EventTypeMethodsApi |  |  | Authorization(header) | Get an event type by source ID and name |
| GET | `/event_type` | getEventTypes | EventTypeMethodsApi |  |  | Authorization(header) | List event types |
| GET | `/event_type/{source_id}` | getEventTypesBySourceID | EventTypeMethodsApi |  |  | Authorization(header) | Get event types by source ID |
| POST | `/event_type` | registerEventTypes | EventTypeMethodsApi |  |  | Authorization(header) | Register one or more event types |
| POST | `/socket.io` | pollSIO | SocketIOEndpointsApi |  |  | Authorization(header) | Poll events and actions (SocketIO) |
| GET | `/socket.io` | subscribeSIO | SocketIOEndpointsApi |  |  | Authorization(header) | Subscribe to events and actions (SocketIO) |
| GET | `/action/{source_id}` | subscribeActionWS | WebSocketEndpointsApi | names |  | Authorization(header) | Subscribe to actions by source ID (WebSocket) |
| GET | `/event/{source_id}` | subscribeEventWS | WebSocketEndpointsApi | names |  | Authorization(header) | Subscribe to events by source ID (WebSocket) |
| DELETE | `/ysk/{id}` | deleteYskCard | YSKEndpointsApi |  |  | Authorization(header) | Not display YSK card |
| GET | `/ysk` | getYskCard | YSKEndpointsApi |  |  | Authorization(header) | Get need display YSK card |
