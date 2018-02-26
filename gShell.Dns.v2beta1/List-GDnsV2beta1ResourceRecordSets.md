# <a name="topofpage"></a>List-GDnsV2beta1ResourceRecordSets
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Enumerate ResourceRecordSets that have been created but not yet deleted.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
List-GDnsV2beta1ResourceRecordSets [-Project] <String> [-ManagedZone] <String> [[-MaxResults] <Int32>]
 [[-Name] <String>] [[-Type] <String>] [-StandardQueryParams <DnsStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Enumerate ResourceRecordSets that have been created but not yet deleted.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GDnsV2beta1ResourceRecordSets -Project $SomeProjectStringObj -ManagedZone $SomeManagedZoneStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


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

### -ManagedZone
Identifies the managed zone addressed by this request.
Can be the managed zone name or id.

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

### -MaxResults
Optional.
Maximum number of results to be returned.
If unspecified, the server will decide how many results to return.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
Restricts the list to return only records with this fully qualified domain name.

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

### -Project
Identifies the project addressed by this request.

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
The standard query parameters for this Api, created with New-GDnsStandardQueryParameters or by creating a new object of type gShell.Dns.v2beta1.DnsStandardQueryParameters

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
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Restricts the list to return only records of this type.
If present, the 'name' parameter must also be present.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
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
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Identifies the managed zone addressed by this request.
Can be the managed zone name or id.

### System.Int32
Optional.
Maximum number of results to be returned.
If unspecified, the server will decide how many results to return.

### System.String
Restricts the list to return only records with this fully qualified domain name.

### System.String
Identifies the project addressed by this request.

### System.String
The email account to be targeted by the service account.

### System.String
Restricts the list to return only records of this type.
If present, the 'name' parameter must also be present.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Dns.v2beta1 Index|gShell.Dns.v2beta1]] | [[API Modules Index|ModulesIndex]]</sub>



