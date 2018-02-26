# Clone-GSQLAdminV1beta4Instances

## SYNOPSIS
Creates a Cloud SQL instance as a clone of the source instance.

## SYNTAX

### WithBody (Default)
```
Clone-GSQLAdminV1beta4Instances [-Project] <String> [-Instance] <String> [-Body] <InstancesCloneRequest>
 [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Clone-GSQLAdminV1beta4Instances [-Project] <String> [-Instance] <String> [-CloneContext <CloneContext>]
 [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a Cloud SQL instance as a clone of the source instance.
The API is not ready for Second Generation instances yet.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Clone-GSQLAdminV1beta4Instances -Project $SomeProjectStringObj -Instance $SomeInstanceStringObj -Body (New-GSQLAdminInstancesCloneRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Clone-GSQLAdminV1beta4Instances -Project $SomeProjectStringObj -Instance $SomeInstanceStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.SQLAdmin.v1beta4.Data.InstancesCloneRequest

```yaml
Type: InstancesCloneRequest
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CloneContext
Contains details about the clone operation.

```yaml
Type: CloneContext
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

### -Instance
The ID of the Cloud SQL instance to be cloned (source).
This does not include the project ID.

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

### -Project
Project ID of the source as well as the clone Cloud SQL instance.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GSQLAdminStandardQueryParameters or by creating a new object of type gShell.SQLAdmin.v1beta4.SQLAdminStandardQueryParameters

```yaml
Type: SQLAdminStandardQueryParameters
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

### Google.Apis.SQLAdmin.v1beta4.Data.InstancesCloneRequest
An object of type Google.Apis.SQLAdmin.v1beta4.Data.InstancesCloneRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The ID of the Cloud SQL instance to be cloned (source).
This does not include the project ID.

### System.String
Project ID of the source as well as the clone Cloud SQL instance.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

