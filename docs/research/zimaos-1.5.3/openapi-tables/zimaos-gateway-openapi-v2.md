BASE_PATH=/v1/gateway
| GET | `/port` | getGatewayPort | GatewayMethodsApi |  |  | Authorization(header) | Get gateway port |
| PUT | `/port` | setGatewayPort | GatewayMethodsApi |  |  | Authorization(header) | Set gateway port |
| GET | `/ssl/ca` | downloadCA | SecurityMethodsApi | type |  | Authorization(header) | Download CA certificate |
| GET | `/ssl` | getSSLInfo | SecurityMethodsApi |  |  | Authorization(header) | Get SSL configuration information |
| POST | `/ssl` | setSSLConfig | SecurityMethodsApi |  |  | Authorization(header) | Set SSL configuration |
| PUT | `/ssl` | setSSLStatus | SecurityMethodsApi | status |  | Authorization(header) | Set SSL status |
