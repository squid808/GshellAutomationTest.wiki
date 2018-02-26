# <a name="topofpage"></a>Clear-GAppStateV1States
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Clears (sets to empty) the data for the passed key if and only if the passed version matches the currently stored version.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Clear-GAppStateV1States [-StateKey] <Int32> [[-CurrentDataVersion] <String>]
 [-StandardQueryParams <AppStateStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Clears (sets to empty) the data for the passed key if and only if the passed version matches the currently stored version.
This method results in a conflict error on version mismatch.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Clear-GAppStateV1States -StateKey $SomeStateKeyIntObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -CurrentDataVersion
The version of the data to be cleared.
Version strings are returned by the server.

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
Position: 2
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
Position: 3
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

### System.String
The version of the data to be cleared.
Version strings are returned by the server.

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

[[Delete-GAppStateV1States]]  
[[Get-GAppStateV1States]]  
[[List-GAppStateV1States]]  
[[Update-GAppStateV1States]]

<sub>[Back To Top](#topofpage) | [[gShell.AppState.v1 Index|gShell.AppState.v1]] | [[API Modules Index|ModulesIndex]]</sub>



