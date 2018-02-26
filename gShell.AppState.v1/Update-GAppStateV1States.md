# <a name="topofpage"></a>Update-GAppStateV1States
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Update the data associated with the input key if and only if the passed version matches the currently stored version.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Update-GAppStateV1States [-StateKey] <Int32> [[-CurrentStateVersion] <String>] [-Body] <UpdateRequest>
 [-StandardQueryParams <AppStateStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Update-GAppStateV1States [-StateKey] <Int32> [[-CurrentStateVersion] <String>] [-Data <String>]
 [-Kind <String>] [-StandardQueryParams <AppStateStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Update the data associated with the input key if and only if the passed version matches the currently stored version.
This method is safe in the face of concurrent writes.
Maximum per-key size is 128KB.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Update-GAppStateV1States -StateKey $SomeStateKeyIntObj -Body (New-GAppStateUpdateRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Update-GAppStateV1States -StateKey $SomeStateKeyIntObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.AppState.v1.Data.UpdateRequest

```yaml
Type: UpdateRequest
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CurrentStateVersion
The version of the app state your application is attempting to update.
If this does not match the current version, this method will return a conflict error.
If there is no data stored on the server for this key, the update will succeed irrespective of the value of this parameter.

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

### -Data
The new app state data that your application is trying to update with.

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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kind
Uniquely identifies the type of this resource.
Value is always the fixed string appstate#updateRequest.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAppStateStandardQueryParameters or by creating a new object of type gShell.AppState.v1.AppStateStandardQueryParameters

```yaml
Type: AppStateStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -StateKey
The key for the data to be retrieved.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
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
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.AppState.v1.Data.UpdateRequest
An object of type Google.Apis.AppState.v1.Data.UpdateRequest

### System.String
The version of the app state your application is attempting to update.
If this does not match the current version, this method will return a conflict error.
If there is no data stored on the server for this key, the update will succeed irrespective of the value of this parameter.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int32
The key for the data to be retrieved.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Clear-GAppStateV1States]]  
[[Delete-GAppStateV1States]]  
[[Get-GAppStateV1States]]  
[[List-GAppStateV1States]]

<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>



