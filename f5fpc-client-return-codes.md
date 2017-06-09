|Command status|hex value|shell value|description|
| --- | --- | --- | --- |
| CLI_ERROR_SUCCESS | 0x0 | 0 | The command line operation was successful. |
| CLI_ERROR_USERS_DISCONNECT | 0x150 | 80 | The user was disconnected |
| CLI_ERROR_LOGON_FAILURE | 0x151 | 81 | Login failed due to incorrect authenticaion information or login errors. |
| CLI_ERROR_ATTENTION_REQUIRED | 0x154 | 84 | The user's attention is required. |
| CLI_ERROR_GENERIC_FAILURE | 0x155 | 85 | An error occurred in the system API. |
| CLI_ERROR_UNKNOWN_PARAMETER | 0x156 | 86 | An incorrect or unknown parameter was passed to the command line. |
| CLI_ERROR_WRONG_VALUE | 0x157 | 87 | This is an undefined error. |
| CLI_ERROR_UNKNOWN_SESSION_ID | 0x158 | 88 | An unknown session ID was encountered. The user should reconnect to the server. |
| CLI_ERROR_NO_PROFILE | 0x15B | 91 | No such profile exists. |
| CLI_ERROR_MSGQ_OPEN_FAILURE | 0x15D | 93 | The system failed to open the message queue. |
| CLI_ERROR_OPERATION_IN_PROGRESS | 0x15F | 95 | An operation is in progress, please retry. |
| kss_Initialized | 1 | 1 | The session is initialized. |
| kss_LogonInProgress | 2 | 2 | The user login is in progress. |
| kss_Idle | 3 | 3 | The session is idle. |
| kss_Established | 5 | 5 | The session is established. |
| kss_AttentionReq | 6 | 6 | The session requires the user's attention. |
| kss_LogonDenied | 7 | 7 | Login was denied. |
| kss_LoggedOut | 8 | 8 | The user is logged out of the server |

*Source: https://support.f5.com/content/kb/en-us/products/big-ip_apm/manuals/product/apm-client-configuration-11-4-0/_jcr_content/pdfAttach/download/file.res/BIG-IP_Access_Policy_Manager__Edge_Client_and_Application_Configuration.pdf*
