# Get-GSQLAdminV1beta3BackupRuns

## SYNOPSIS
Retrieves information about a specified backup run for a Cloud SQL instance.

## SYNTAX

```
Get-GSQLAdminV1beta3BackupRuns [-Project] <String> [-Instance] <String> [-BackupConfiguration] <String>
 [-DueTime] <String> [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Retrieves information about a specified backup run for a Cloud SQL instance.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GSQLAdminV1beta3BackupRuns -Project $SomeProjectStringObj -Instance $SomeInstanceStringObj -BackupConfiguration $SomeBackupConfigurationStringObj -DueTime $SomeDueTimeStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -BackupConfiguration
Identifier for the backup configuration.
This gets generated automatically when a backup configuration is created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DueTime
The start time of the four-hour backup window.
The backup can occur any time in the window.
The time is in RFC 3339 format, for example 2012-11-15T16:19:00.094Z.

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

### -Instance
Cloud SQL instance ID.
This does not include the project ID.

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

### -Project
Project ID of the project that contains the instance.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GSQLAdminStandardQueryParameters or by creating a new object of type gShell.SQLAdmin.v1beta3.SQLAdminStandardQueryParameters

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
Position: 5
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

### System.String
Identifier for the backup configuration.
This gets generated automatically when a backup configuration is created.

### System.String
The start time of the four-hour backup window.
The backup can occur any time in the window.
The time is in RFC 3339 format, for example 2012-11-15T16:19:00.094Z.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Cloud SQL instance ID.
This does not include the project ID.

### System.String
Project ID of the project that contains the instance.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

