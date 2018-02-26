# <a name="topofpage"></a>SetAvailableProductSet-GAndroidEnterpriseV1Users
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Modifies the set of products that a user is entitled to access (referred to as whitelisted products).  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
SetAvailableProductSet-GAndroidEnterpriseV1Users [-EnterpriseId] <String> [-UserId] <String>
 [-Body] <ProductSet> [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
SetAvailableProductSet-GAndroidEnterpriseV1Users [-EnterpriseId] <String> [-UserId] <String> [-Kind <String>]
 [-ProductId <System.Collections.Generic.IList`1[System.String]>] [-ProductSetBehavior <String>]
 [-ProductVisibility <System.Collections.Generic.IList`1[Google.Apis.AndroidEnterprise.v1.Data.ProductVisibility]>]
 [-StandardQueryParams <AndroidEnterpriseStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Modifies the set of products that a user is entitled to access (referred to as whitelisted products).
Only products that are approved or products that were previously approved (products with revoked approval) can be whitelisted.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> SetAvailableProductSet-GAndroidEnterpriseV1Users -EnterpriseId $SomeEnterpriseIdStringObj -UserId $SomeUserIdStringObj -Body (New-GAndroidEnterpriseProductSetObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> SetAvailableProductSet-GAndroidEnterpriseV1Users -EnterpriseId $SomeEnterpriseIdStringObj -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.AndroidEnterprise.v1.Data.ProductSet

```yaml
Type: ProductSet
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EnterpriseId
The ID of the enterprise.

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

### -Kind
Identifies what kind of resource this is.
Value: the fixed string 'androidenterprise#productSet'.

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
The list of product IDs making up the set of products.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProductSetBehavior
The interpretation of this product set.
'unknown' should never be sent and is ignored if received.
'whitelist' means that the user is entitled to access the product set.
'includeAll' means that all products are accessible, including products that are approved, products with revoked approval, and products that have never been approved.
'allApproved' means that the user is entitled to access all products that are approved for the enterprise.
If the value is 'allApproved' or 'includeAll', the productId field is ignored.
If no value is provided, it is interpreted as 'whitelist' for backwards compatibility.
Further 'allApproved' or 'includeAll' does not enable automatic visibility of 'alpha' or 'beta' tracks for Android app.
Use ProductVisibility to enable 'alpha' or 'beta' tracks per user.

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

### -ProductVisibility
Additional list of product IDs making up the product set.
Unlike the productID array, in this list It's possible to specify which tracks (alpha, beta, production) of a product are visible to the user.
See ProductVisibility and its fields for more information.
Specifying the same product ID both here and in the productId array is not allowed and it will result in an error.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.AndroidEnterprise.v1.Data.ProductVisibility]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAndroidEnterpriseStandardQueryParameters or by creating a new object of type gShell.AndroidEnterprise.v1.AndroidEnterpriseStandardQueryParameters

```yaml
Type: AndroidEnterpriseStandardQueryParameters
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

### -UserId
The ID of the user.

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
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.AndroidEnterprise.v1.Data.ProductSet
An object of type Google.Apis.AndroidEnterprise.v1.Data.ProductSet

### System.String
The ID of the enterprise.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The email account to be targeted by the service account.

### System.String
The ID of the user.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GAndroidEnterpriseV1Users]]  
[[GenerateAuthenticationToken-GAndroidEnterpriseV1Users]]  
[[GenerateToken-GAndroidEnterpriseV1Users]]  
[[GetAvailableProductSet-GAndroidEnterpriseV1Users]]  
[[Get-GAndroidEnterpriseV1Users]]  
[[Insert-GAndroidEnterpriseV1Users]]  
[[List-GAndroidEnterpriseV1Users]]  
[[Patch-GAndroidEnterpriseV1Users]]  
[[RevokeDeviceAccess-GAndroidEnterpriseV1Users]]  
[[RevokeToken-GAndroidEnterpriseV1Users]]  
[[Update-GAndroidEnterpriseV1Users]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>



