# <a name="topofpage"></a>Insert-GGmailV1UsersMessages
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Directly inserts a message into only this user's mailbox similar to IMAP APPEND, bypassing most scanning and classification.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GGmailV1UsersMessages [-UserId] <String> [[-Deleted] <Boolean>]
 [[-InternalDateSource] <InternalDateSourceEnum>] [-Body] <Message>
 [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### MediaNoBody
```
Insert-GGmailV1UsersMessages [-UserId] <String> [[-Deleted] <Boolean>]
 [[-InternalDateSource] <InternalDateSourceEnum>] [[-Alt] <AltEnum>]
 [[-MediaUploadInternalDateSource] <InternalDateSourceEnum>] [-SourceFilePath] <String> -ContentType <String>
 [[-HistoryId] <UInt64>] [[-Id] <String>] [[-InternalDate] <Int64>]
 [[-LabelIds] <System.Collections.Generic.IList`1[System.String]>] [[-Payload] <MessagePart>] [[-Raw] <String>]
 [[-SizeEstimate] <Int32>] [[-Snippet] <String>] [[-ThreadId] <String>]
 [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### MediaWithBody
```
Insert-GGmailV1UsersMessages [-UserId] <String> [[-Deleted] <Boolean>]
 [[-InternalDateSource] <InternalDateSourceEnum>] [[-Alt] <AltEnum>]
 [[-MediaUploadInternalDateSource] <InternalDateSourceEnum>] [-SourceFilePath] <String> -ContentType <String>
 [-Body] <Message> [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GGmailV1UsersMessages [-UserId] <String> [[-Deleted] <Boolean>]
 [[-InternalDateSource] <InternalDateSourceEnum>] [[-HistoryId] <UInt64>] [[-Id] <String>]
 [[-InternalDate] <Int64>] [[-LabelIds] <System.Collections.Generic.IList`1[System.String]>]
 [[-Payload] <MessagePart>] [[-Raw] <String>] [[-SizeEstimate] <Int32>] [[-Snippet] <String>]
 [[-ThreadId] <String>] [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Directly inserts a message into only this user's mailbox similar to IMAP APPEND, bypassing most scanning and classification.
Does not send a message.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GGmailV1UsersMessages -UserId $SomeUserIdStringObj -Body (New-GGmailMessageObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GGmailV1UsersMessages -UserId $SomeUserIdStringObj -SourceFilePath $SomeSourceFilePathStringObj -Body (New-GGmailMessageObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 3
```
PS C:\> Insert-GGmailV1UsersMessages -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 4
```
PS C:\> Insert-GGmailV1UsersMessages -UserId $SomeUserIdStringObj -SourceFilePath $SomeSourceFilePathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Alt
Description for object of type Google.Apis.Gmail.v1.UsersResource.MessagesResource.InsertMediaUpload.AltEnum is unavailable.

```yaml
Type: AltEnum
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:
Accepted values: Json

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Body
An object of type Google.Apis.Gmail.v1.Data.Message

```yaml
Type: Message
Parameter Sets: WithBody, MediaWithBody
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ContentType
The content type for this file

```yaml
Type: String
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Deleted
Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator.
Only used for G Suite accounts.

Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator.
Only used for G Suite accounts.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HistoryId
The ID of the last history record that modified this message.

```yaml
Type: UInt64
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Id
The immutable ID of the message.

```yaml
Type: String
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InternalDate
The internal message creation timestamp (epoch ms), which determines ordering in the inbox.
For normal SMTP-received email, this represents the time the message was originally accepted by Google, which is more reliable than the Date header.
However, for API-migrated mail, it can be configured by client to be based on the Date header.

```yaml
Type: Int64
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InternalDateSource
Source for Gmail's internal date of the message.

```yaml
Type: InternalDateSourceEnum
Parameter Sets: (All)
Aliases:
Accepted values: DateHeader, ReceivedTime

Required: False
Position: 8
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LabelIds
List of IDs of labels applied to this message.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MediaUploadInternalDateSource
Source for Gmail's internal date of the message.

```yaml
Type: InternalDateSourceEnum
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:
Accepted values: DateHeader, ReceivedTime

Required: False
Position: 10
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Payload
The parsed email structure in the message parts.

```yaml
Type: MessagePart
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Raw
The entire email message in an RFC 2822 formatted and base64url encoded string.
Returned in messages.get and drafts.get responses when the format=RAW parameter is supplied.

```yaml
Type: String
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SizeEstimate
Estimated size in bytes of the message.

```yaml
Type: Int32
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Snippet
A short part of the message text.

```yaml
Type: String
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SourceFilePath
The path of the target file to upload, including filename and extension.

```yaml
Type: String
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:

Required: True
Position: 15
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GGmailStandardQueryParameters or by creating a new object of type gShell.Gmail.v1.GmailStandardQueryParameters

```yaml
Type: GmailStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ThreadId
The ID of the thread the message belongs to.
To add a message or draft to a thread, the following criteria must be met:

- The requested threadId must be specified on the Message or Draft.Message you supply with your request.
- The References and In-Reply-To headers must be set in compliance with the RFC 2822 standard.
- The Subject headers must match.

```yaml
Type: String
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UserId
The user's email address.
The special value me can be used to indicate the authenticated user.

The user's email address.
The special value me can be used to indicate the authenticated user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 19
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Gmail.v1.UsersResource.MessagesResource.InsertMediaUpload.AltEnum
Description for object of type Google.Apis.Gmail.v1.UsersResource.MessagesResource.InsertMediaUpload.AltEnum is unavailable.

### Google.Apis.Gmail.v1.Data.Message
An object of type Google.Apis.Gmail.v1.Data.Message

### System.Boolean
Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator.
Only used for G Suite accounts.

### System.Boolean
Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator.
Only used for G Suite accounts.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.UInt64
The ID of the last history record that modified this message.

### System.String
The immutable ID of the message.

### System.Int64
The internal message creation timestamp (epoch ms), which determines ordering in the inbox.
For normal SMTP-received email, this represents the time the message was originally accepted by Google, which is more reliable than the Date header.
However, for API-migrated mail, it can be configured by client to be based on the Date header.

### Google.Apis.Gmail.v1.UsersResource.MessagesResource.InsertRequest.InternalDateSourceEnum
Source for Gmail's internal date of the message.

### IList<string>
List of IDs of labels applied to this message.

### Google.Apis.Gmail.v1.UsersResource.MessagesResource.InsertMediaUpload.InternalDateSourceEnum
Source for Gmail's internal date of the message.

### Google.Apis.Gmail.v1.Data.MessagePart
The parsed email structure in the message parts.

### System.String
The entire email message in an RFC 2822 formatted and base64url encoded string.
Returned in messages.get and drafts.get responses when the format=RAW parameter is supplied.

### System.Int32
Estimated size in bytes of the message.

### System.String
A short part of the message text.

### System.String
The path of the target file to upload, including filename and extension.

### System.String
The email account to be targeted by the service account.

### System.String
The ID of the thread the message belongs to.
To add a message or draft to a thread, the following criteria must be met:

- The requested threadId must be specified on the Message or Draft.Message you supply with your request.
- The References and In-Reply-To headers must be set in compliance with the RFC 2822 standard.
- The Subject headers must match.

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[BatchDelete-GGmailV1UsersMessages]]  
[[BatchModify-GGmailV1UsersMessages]]  
[[Delete-GGmailV1UsersMessages]]  
[[Get-GGmailV1UsersMessages]]  
[[Import-GGmailV1UsersMessages]]  
[[List-GGmailV1UsersMessages]]  
[[Modify-GGmailV1UsersMessages]]  
[[Send-GGmailV1UsersMessages]]  
[[Trash-GGmailV1UsersMessages]]  
[[Untrash-GGmailV1UsersMessages]]

<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>



