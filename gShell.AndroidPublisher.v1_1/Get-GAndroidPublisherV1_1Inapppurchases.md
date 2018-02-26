# <a name="topofpage"></a>Get-GAndroidPublisherV1_1Inapppurchases
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Checks the purchase and consumption status of an inapp item.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Get-GAndroidPublisherV1_1Inapppurchases [-PackageName] <String> [-ProductId] <String> [-Token] <String>
 [-StandardQueryParams <AndroidPublisherStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Checks the purchase and consumption status of an inapp item.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GAndroidPublisherV1_1Inapppurchases -PackageName $SomePackageNameStringObj -ProductId $SomeProductIdStringObj -Token $SomeTokenStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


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

### -PackageName
The package name of the application the inapp product was sold in (for example, 'com.some.thing').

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

### -ProductId
The inapp product SKU (for example, 'com.some.thing.inapp1').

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
The standard query parameters for this Api, created with New-GAndroidPublisherStandardQueryParameters or by creating a new object of type gShell.AndroidPublisher.v1_1.AndroidPublisherStandardQueryParameters

```yaml
Type: AndroidPublisherStandardQueryParameters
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

### -Token
The token provided to the user's device when the inapp product was purchased.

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
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The package name of the application the inapp product was sold in (for example, 'com.some.thing').

### System.String
The inapp product SKU (for example, 'com.some.thing.inapp1').

### System.String
The email account to be targeted by the service account.

### System.String
The token provided to the user's device when the inapp product was purchased.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.AndroidPublisher.v1_1 Index|gShell.AndroidPublisher.v1_1]] | [[API Modules Index|ModulesIndex]]</sub>



