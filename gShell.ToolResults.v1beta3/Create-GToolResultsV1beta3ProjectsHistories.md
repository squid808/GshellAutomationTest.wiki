# Create-GToolResultsV1beta3ProjectsHistories

## SYNOPSIS
Creates a History.

## SYNTAX

### WithBody (Default)
```
Create-GToolResultsV1beta3ProjectsHistories [-ProjectId] <String> [[-RequestId] <String>] [-Body] <History>
 [-StandardQueryParams <ToolResultsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Create-GToolResultsV1beta3ProjectsHistories [-ProjectId] <String> [[-RequestId] <String>]
 [-DisplayName <String>] [-HistoryId <String>] [-Name <String>]
 [-StandardQueryParams <ToolResultsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a History.

The returned History will have the id set.

May return any of the following canonical error codes:

- PERMISSION_DENIED - if the user is not authorized to write to project - INVALID_ARGUMENT - if the request is malformed - NOT_FOUND - if the containing project does not exist

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Create-GToolResultsV1beta3ProjectsHistories -ProjectId $SomeProjectIdStringObj -Body (New-GToolResultsHistoryObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Create-GToolResultsV1beta3ProjectsHistories -ProjectId $SomeProjectIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.ToolResults.v1beta3.Data.History

```yaml
Type: History
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DisplayName
A short human-readable (plain text) name to display in the UI.
Maximum of 100 characters.

- In response: present if set during create. - In create request: optional

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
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
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HistoryId
A unique identifier within a project for this History.

Returns INVALID_ARGUMENT if this field is set or overwritten by the caller.

- In response always set - In create request: never set

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
A name to uniquely identify a history within a project.
Maximum of 100 characters.

- In response always set - In create request: always set

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProjectId
A Project id.

Required.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RequestId
A unique request ID for server to detect duplicated requests.
For example, a UUID.

Optional, but strongly recommended.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GToolResultsStandardQueryParameters or by creating a new object of type gShell.ToolResults.v1beta3.ToolResultsStandardQueryParameters

```yaml
Type: ToolResultsStandardQueryParameters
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
Position: 4
Default value: None
Accept pipeline input: False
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

## INPUTS

### Google.Apis.ToolResults.v1beta3.Data.History
An object of type Google.Apis.ToolResults.v1beta3.Data.History

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
A Project id.

Required.

### System.String
A unique request ID for server to detect duplicated requests.
For example, a UUID.

Optional, but strongly recommended.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

