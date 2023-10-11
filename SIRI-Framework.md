# Structure LEADER 

The description of SIRI services refers to a LEADER structure.

LEADER | | 1:1 | xxxDelivery | voir xxxDelivery.
-- | -- | -- | -- | --

The Leader is (indirectly) defined in the SIRI specification by the following attributes

| **xxxDelivery** | xxxDelivery | Min : Max  | Data Type | Delivery for xxx Service |
|-------------|-------------|--|------------|--------------------------|
| **Log**        |ResponseTimestamp | 1:1 |xsd:dateTime| Time individual response element was created |
|**Endpoint properties**         |RequestMessageRef | 0:1 | ➡️ MessageQualifier| For direct requests, Identifier of request that this Delivery satisfies |
|**Endpoint properties**   |SubscriberRef | 0:1 | ➡️ ParticipantCode| Required if Delivery is for a Subscription, Participant Reference of Subscriber |
|**Endpoint properties**   |SubscriptionFilterRef| 0:1 |➡️SubcriptionFilterCode |Unique identifier of Subscription filter to which this subscription is assigned. If there is only a single filter, then can be omitted |
|**Endpoint properties**   |SubscriptionRef| 1:1 |➡️SubscriptionQualifier |Required if Delivery is for a Subscription, Identifier of Subscription issued by Requestor. Unique within Subscriber (i.e. within `ParticipantRef` of Subscriber), and SIRI Functional Service type. |
|**Delegation** |DelegatorAddress| 0:1 | Xsd:anyURI |Address of original Consumer, i.e. requesting system to which delegating response is to be returned |
|**Delegation**|DelegatorRef | 0:1 | ➡️ ParticipantCode |Identifier of delegating system that originated message |
|Status       |Status| 0:1 | xsd:boolean | Whether the complete request could be processed successfully or not. Default is true. If any of the individual requests within the delivery failed, should be set to false |
| **Status** |ErrorCondition  | 0:1 | +Structure | Description of any error or warning conditions that apply to the specific functional request or response |
|**Status**|   |  | choice | One of the following Error codes |
|**Status**| a)CapabilityNotSupportedError |  -1:1  | + Error | Error: Capability not supported |
|**Status**| b)AccessNotAllowedError |  -1:1  | + Error | Error: Requestor is not authorised to the service or data requested |
|**Status**| c)NoInfoForTopicError |  -1:1  | + Error | Error: Valid request was made but service does not hold any data for the requested topic expression |
|**Status**| d)AllowedResourceUsageExceededError |  -1:1  | + Error | Error: Valid request was made but request would exceed the permitted resource usage of the client |
|**Status**| e)OtherError |  -1:1  | + Error | Error other than a well-defined category. |
|**Status**| Description|  0:1  |➡️ ErrorDescription | Description of Error |
|**Status**| ValidUntil |  0:1  | xsd:dateTime  | End of data horizon of the data producer |
|**Status**| ShortestPossibleCycle |  0:1  | PositiveDurationType  | Minimum interval at which updates can be sent |
|    | DefaultLanguage |  0:1  | Xsd:language | Default language for text elements |

The LEADER structure is used in both SIRI request/response and publish/subscribe communication patterns. In SIRI request/response, the LEADER message is used to return the [response](https://github.com/TuThoThai/SIRI/wiki/SIRI-XML-schema#response) to a SIRI service request. In SIRI publish/subscribe, the LEADER message is used to deliver updates to subscribers.