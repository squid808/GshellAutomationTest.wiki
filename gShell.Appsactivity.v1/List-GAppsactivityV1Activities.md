# <a name="topofpage"></a>List-GAppsactivityV1Activities
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Returns a list of activities visible to the current logged in user.  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
List-GAppsactivityV1Activities [[-DriveAncestorId] <String>] [[-DriveFileId] <String>]
 [[-GroupingStrategy] <GroupingStrategyEnum>] [[-PageSize] <Int32>] [[-Source] <String>] [[-UserId] <String>]
 [-StandardQueryParams <AppsactivityStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Returns a list of activities visible to the current logged in user.
Visible activities are determined by the visiblity settings of the object that was acted on, e.g.
Drive files a user can see.
An activity is a record of past events.
Multiple events may be merged if they are similar.
A request is scoped to activities from a given Google service using the source parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GAppsactivityV1Activities
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -DriveAncestorId
Description for object of type System.String is unavailable.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DriveFileId
Description for object of type System.String is unavailable.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -GroupingStrategy
Indicates the strategy to use when grouping singleEvents items in the associated combinedEvent object.

```yaml
Type: GroupingStrategyEnum
Parameter Sets: (All)
Aliases:
Accepted values: DriveUi, None

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PageSize
The maximum number of events to return on a page.
The response includes a continuation token if there are more events.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Source
The Google service from which to return activities.
Possible values of source are:

- drive.google.com

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAppsactivityStandardQueryParameters or by creating a new object of type gShell.Appsactivity.v1.AppsactivityStandardQueryParameters

```yaml
Type: AppsactivityStandardQueryParameters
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
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserId
Indicates the user to return activity for.
Use the special value me to indicate the currently authenticated user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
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
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
Description for object of type System.String is unavailable.

### System.String
Description for object of type System.String is unavailable.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### Google.Apis.Appsactivity.v1.ActivitiesResource.ListRequest.GroupingStrategyEnum
Indicates the strategy to use when grouping singleEvents items in the associated combinedEvent object.

### System.Int32
The maximum number of events to return on a page.
The response includes a continuation token if there are more events.

### System.String
The Google service from which to return activities.
Possible values of source are:

- drive.google.com

### System.String
The email account to be targeted by the service account.

### System.String
Indicates the user to return activity for.
Use the special value me to indicate the currently authenticated user.  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Appsactivity.v1 Index|gShell.Appsactivity.v1]] | [[API Modules Index|ModulesIndex]]</sub>



