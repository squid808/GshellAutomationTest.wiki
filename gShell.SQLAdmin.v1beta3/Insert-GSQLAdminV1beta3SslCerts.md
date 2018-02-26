# Insert-GSQLAdminV1beta3SslCerts

## SYNOPSIS
Creates an SSL certificate and returns the certificate, the associated private key, and the server certificate authority.

## SYNTAX

### WithBody (Default)
```
Insert-GSQLAdminV1beta3SslCerts [-Project] <String> [-Instance] <String> [-Body] <SslCertsInsertRequest>
 [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GSQLAdminV1beta3SslCerts [-Project] <String> [-Instance] <String> [-CommonName <String>]
 [-StandardQueryParams <SQLAdminStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates an SSL certificate and returns the certificate, the associated private key, and the server certificate authority.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GSQLAdminV1beta3SslCerts -Project $SomeProjectStringObj -Instance $SomeInstanceStringObj -Body (New-GSQLAdminSslCertsInsertRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GSQLAdminV1beta3SslCerts -Project $SomeProjectStringObj -Instance $SomeInstanceStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -Body
An object of type Google.Apis.SQLAdmin.v1beta3.Data.SslCertsInsertRequest

```yaml
Type: SslCertsInsertRequest
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CommonName
User supplied name.
Must be a distinct name from the other certificates for this instance.
New certificates will not be usable until the instance is restarted.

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

### -Instance
Cloud SQL instance ID.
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
Project ID of the project to which the newly created Cloud SQL instances should belong.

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

### Google.Apis.SQLAdmin.v1beta3.Data.SslCertsInsertRequest
An object of type Google.Apis.SQLAdmin.v1beta3.Data.SslCertsInsertRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Cloud SQL instance ID.
This does not include the project ID.

### System.String
Project ID of the project to which the newly created Cloud SQL instances should belong.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

