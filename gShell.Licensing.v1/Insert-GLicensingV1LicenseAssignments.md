# <a name="topofpage"></a>Insert-GLicensingV1LicenseAssignments
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Assign License.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GLicensingV1LicenseAssignments [-ProductId] <String> [-SkuId] <String> [-Body] <LicenseAssignmentInsert>
 [-StandardQueryParams <LicensingStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GLicensingV1LicenseAssignments [-ProductId] <String> [-SkuId] <String> [-UserId <String>]
 [-StandardQueryParams <LicensingStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Assign License.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GLicensingV1LicenseAssignments -ProductId $SomeProductIdStringObj -SkuId $SomeSkuIdStringObj -Body (New-GLicensingLicenseAssignmentInsertObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GLicensingV1LicenseAssignments -ProductId $SomeProductIdStringObj -SkuId $SomeSkuIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Licensing.v1.Data.LicenseAssignmentInsert

```yaml
Type: LicenseAssignmentInsert
Parameter Sets: WithBody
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

### -ProductId
Name for product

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

### -SkuId
Name for sku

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
The standard query parameters for this Api, created with New-GLicensingStandardQueryParameters or by creating a new object of type gShell.Licensing.v1.LicensingStandardQueryParameters

```yaml
Type: LicensingStandardQueryParameters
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

### -UserId
Email id of the user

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
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Licensing.v1.Data.LicenseAssignmentInsert
An object of type Google.Apis.Licensing.v1.Data.LicenseAssignmentInsert

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Name for product

### System.String
Name for sku

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GLicensingV1LicenseAssignments]]  
[[Get-GLicensingV1LicenseAssignments]]  
[[ListForProductAndSku-GLicensingV1LicenseAssignments]]  
[[ListForProduct-GLicensingV1LicenseAssignments]]  
[[Patch-GLicensingV1LicenseAssignments]]  
[[Update-GLicensingV1LicenseAssignments]]

<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>



