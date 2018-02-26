# <a name="topofpage"></a>New-GAndroidEnterpriseProductSetObj
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
{{Fill in the Synopsis}}  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
New-GAndroidEnterpriseProductSetObj [[-Kind] <String>]
 [[-ProductId] <System.Collections.Generic.IList`1[System.String]>] [[-ProductSetBehavior] <String>]
 [[-ProductVisibility] <System.Collections.Generic.IList`1[Google.Apis.AndroidEnterprise.v1.Data.ProductVisibility]>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
{{Fill in the Description}}  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Kind
Identifies what kind of resource this is.
Value: the fixed string 'androidenterprise#productSet'.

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

### -ProductId
The list of product IDs making up the set of products.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

### System.String
System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Collections.Generic.IList`1[[Google.Apis.AndroidEnterprise.v1.Data.ProductVisibility, Google.Apis.AndroidEnterprise.v1, Version=1.32.2.1141, Culture=neutral, PublicKeyToken=4b01fa6e34db77ab]]
  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS

### Google.Apis.AndroidEnterprise.v1.Data.ProductSet
  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidEnterprise.v1 Index|gShell.AndroidEnterprise.v1]] | [[API Modules Index|ModulesIndex]]</sub>
