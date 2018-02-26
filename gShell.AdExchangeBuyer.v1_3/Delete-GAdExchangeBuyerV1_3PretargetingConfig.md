# Delete-GAdExchangeBuyerV1_3PretargetingConfig

## SYNOPSIS
Deletes an existing pretargeting config.

## SYNTAX

```
Delete-GAdExchangeBuyerV1_3PretargetingConfig [-AccountId] <Int64> [-ConfigId] <Int64>
 [-StandardQueryParams <AdExchangeBuyerStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deletes an existing pretargeting config.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Delete-GAdExchangeBuyerV1_3PretargetingConfig -AccountId $SomeAccountIdLongObj -ConfigId $SomeConfigIdLongObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -AccountId
The account id to delete the pretargeting config for.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ConfigId
The specific id of the configuration to delete.

```yaml
Type: Int64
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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAdExchangeBuyerStandardQueryParameters or by creating a new object of type gShell.AdExchangeBuyer.v1_3.AdExchangeBuyerStandardQueryParameters

```yaml
Type: AdExchangeBuyerStandardQueryParameters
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

### System.Int64
The account id to delete the pretargeting config for.

### System.Int64
The specific id of the configuration to delete.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

