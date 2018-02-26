# <a name="topofpage"></a>Patch-GLicensingV1LicenseAssignments
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Assign License.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Patch-GLicensingV1LicenseAssignments [-ProductId] <String> [-SkuId] <String> [-UserId] <String>
 [-Body] <LicenseAssignment> [-StandardQueryParams <LicensingStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Patch-GLicensingV1LicenseAssignments [-ProductId] <String> [-SkuId] <String> [-UserId] <String>
 [-Etags <String>] [-Kind <String>] [-LicenseAssignmentProductId <String>] [-ProductName <String>]
 [-SelfLink <String>] [-LicenseAssignmentSkuId <String>] [-SkuName <String>]
 [-LicenseAssignmentUserId <String>] [-StandardQueryParams <LicensingStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Assign License.
This method supports patch semantics.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Patch-GLicensingV1LicenseAssignments -ProductId $SomeProductIdStringObj -SkuId $SomeSkuIdStringObj -UserId $SomeUserIdStringObj -Body (New-GLicensingLicenseAssignmentObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Patch-GLicensingV1LicenseAssignments -ProductId $SomeProductIdStringObj -SkuId $SomeSkuIdStringObj -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Licensing.v1.Data.LicenseAssignment

```yaml
Type: LicenseAssignment
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Etags
ETag of the resource.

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

### -Kind
Identifies the resource as a LicenseAssignment.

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

### -LicenseAssignmentProductId
Id of the product.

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

### -LicenseAssignmentSkuId
Id of the sku of the product.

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

### -LicenseAssignmentUserId
Email id of the user.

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

### -ProductName
Display Name of the product.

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

### -SelfLink
Link to this page.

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

### -SkuId
Name for sku for which license would be revoked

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

### -SkuName
Display Name of the sku of the product.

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
email id or unique Id of the user

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 5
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

### Google.Apis.Licensing.v1.Data.LicenseAssignment
An object of type Google.Apis.Licensing.v1.Data.LicenseAssignment

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Name for product

### System.String
Name for sku for which license would be revoked

### System.String
The email account to be targeted by the service account.

### System.String
email id or unique Id of the user  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GLicensingV1LicenseAssignments]]  
[[Get-GLicensingV1LicenseAssignments]]  
[[Insert-GLicensingV1LicenseAssignments]]  
[[ListForProductAndSku-GLicensingV1LicenseAssignments]]  
[[ListForProduct-GLicensingV1LicenseAssignments]]  
[[Update-GLicensingV1LicenseAssignments]]

<sub>[Back To Top](#topofpage) | [[gShell.Licensing.v1 Index|gShell.Licensing.v1]] | [[API Modules Index|ModulesIndex]]</sub>



