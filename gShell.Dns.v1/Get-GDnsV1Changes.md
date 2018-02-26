# <a name="topofpage"></a>Get-GDnsV1Changes
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Fetch the representation of an existing Change.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Get-GDnsV1Changes [-Project] <String> [-ManagedZone] <String> [-ChangeId] <String>
 [-StandardQueryParams <DnsStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Fetch the representation of an existing Change.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GDnsV1Changes -Project $SomeProjectStringObj -ManagedZone $SomeManagedZoneStringObj -ChangeId $SomeChangeIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -ChangeId
The identifier of the requested change, from a previous ResourceRecordSetsChangeResponse.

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

### -ManagedZone
Identifies the managed zone addressed by this request.
Can be the managed zone name or id.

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
Identifies the project addressed by this request.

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
The standard query parameters for this Api, created with New-GDnsStandardQueryParameters or by creating a new object of type gShell.Dns.v1.DnsStandardQueryParameters

```yaml
Type: DnsStandardQueryParameters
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
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The identifier of the requested change, from a previous ResourceRecordSetsChangeResponse.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Identifies the managed zone addressed by this request.
Can be the managed zone name or id.

### System.String
Identifies the project addressed by this request.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Create-GDnsV1Changes]]  
[[List-GDnsV1Changes]]

<sub>[Back To Top](#topofpage) | [[gShell.Dns.v1 Index|gShell.Dns.v1]] | [[API Modules Index|ModulesIndex]]</sub>



