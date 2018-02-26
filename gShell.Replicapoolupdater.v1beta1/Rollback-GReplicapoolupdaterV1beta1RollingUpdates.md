# <a name="topofpage"></a>Rollback-GReplicapoolupdaterV1beta1RollingUpdates
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Rolls back the update in state from ROLLING_FORWARD or PAUSED.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Rollback-GReplicapoolupdaterV1beta1RollingUpdates [-Project] <String> [-Zone] <String>
 [-RollingUpdate] <String> [-StandardQueryParams <ReplicapoolupdaterStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Rolls back the update in state from ROLLING_FORWARD or PAUSED.
Has no effect if invoked when the state of the update is ROLLED_BACK.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Rollback-GReplicapoolupdaterV1beta1RollingUpdates -Project $SomeProjectStringObj -Zone $SomeZoneStringObj -RollingUpdate $SomeRollingUpdateStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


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

### -Project
The Google Developers Console project name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RollingUpdate
The name of the update.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GReplicapoolupdaterStandardQueryParameters or by creating a new object of type gShell.Replicapoolupdater.v1beta1.ReplicapoolupdaterStandardQueryParameters

```yaml
Type: ReplicapoolupdaterStandardQueryParameters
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
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Zone
The name of the zone in which the update's target resides.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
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
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The Google Developers Console project name.

### System.String
The name of the update.

### System.String
The email account to be targeted by the service account.

### System.String
The name of the zone in which the update's target resides.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Cancel-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Get-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Insert-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[List-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[ListInstanceUpdates-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Pause-GReplicapoolupdaterV1beta1RollingUpdates]]  
[[Resume-GReplicapoolupdaterV1beta1RollingUpdates]]

<sub>[Back To Top](#topofpage) | [[gShell.Replicapoolupdater.v1beta1 Index|gShell.Replicapoolupdater.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>



