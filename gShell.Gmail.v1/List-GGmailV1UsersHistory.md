# <a name="TopOfPage"></a>List-GGmailV1UsersHistory

## SYNOPSIS
Lists the history of all changes to the given mailbox.  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## SYNTAX

```
List-GGmailV1UsersHistory [-UserId] <String> [[-HistoryTypes] <HistoryTypesEnum>] [[-LabelId] <String>]
 [[-MaxResults] <Int64>] [[-StartHistoryId] <UInt64>] [-StandardQueryParams <GmailStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## DESCRIPTION
Lists the history of all changes to the given mailbox.
History results are returned in chronological order (increasing historyId).  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GGmailV1UsersHistory -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## PARAMETERS

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HistoryTypes
History types to be returned by the function

```yaml
Type: HistoryTypesEnum
Parameter Sets: (All)
Aliases:
Accepted values: LabelAdded, LabelRemoved, MessageAdded, MessageDeleted

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LabelId
Only return messages with a label matching the ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
The maximum number of history records to return.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

### -StartHistoryId
Required.
Returns history records after the specified startHistoryId.
The supplied startHistoryId should be obtained from the historyId of a message, thread, or previous list response.
History IDs increase chronologically but are not contiguous with random gaps in between valid IDs.
Supplying an invalid or out of date startHistoryId typically returns an HTTP 404 error code.
A historyId is typically valid for at least a week, but in some rare circumstances may be valid for only a few hours.
If you receive an HTTP 404 error response, your application should perform a full sync.
If you receive no nextPageToken in the response, there are no updates to retrieve and you can store the returned historyId for a future request.

```yaml
Type: UInt64
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserId
The user's email address.
The special value me can be used to indicate the authenticated user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 6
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
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### Google.Apis.Gmail.v1.UsersResource.HistoryResource.ListRequest.HistoryTypesEnum
History types to be returned by the function

### System.String
Only return messages with a label matching the ID.

### System.Int64
The maximum number of history records to return.

### System.UInt64
Required.
Returns history records after the specified startHistoryId.
The supplied startHistoryId should be obtained from the historyId of a message, thread, or previous list response.
History IDs increase chronologically but are not contiguous with random gaps in between valid IDs.
Supplying an invalid or out of date startHistoryId typically returns an HTTP 404 error code.
A historyId is typically valid for at least a week, but in some rare circumstances may be valid for only a few hours.
If you receive an HTTP 404 error response, your application should perform a full sync.
If you receive no nextPageToken in the response, there are no updates to retrieve and you can store the returned historyId for a future request.

### System.String
The email account to be targeted by the service account.

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## OUTPUTS  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>

<br>
## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


<div style="border-top:1px solid"><sub>[Back To Top](#TopOfPage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[Modules Index|ModulesIndex]]</sub></div>
