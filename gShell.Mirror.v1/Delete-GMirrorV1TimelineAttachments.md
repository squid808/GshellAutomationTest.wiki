# Delete-GMirrorV1TimelineAttachments

## SYNOPSIS
Deletes an attachment from a timeline item.

## SYNTAX

```
Delete-GMirrorV1TimelineAttachments [-ItemId] <String> [-AttachmentId] <String>
 [-StandardQueryParams <MirrorStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deletes an attachment from a timeline item.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Delete-GMirrorV1TimelineAttachments -ItemId $SomeItemIdStringObj -AttachmentId $SomeAttachmentIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -AttachmentId
The ID of the attachment.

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

### -ItemId
The ID of the timeline item the attachment belongs to.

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
The standard query parameters for this Api, created with New-GMirrorStandardQueryParameters or by creating a new object of type gShell.Mirror.v1.MirrorStandardQueryParameters

```yaml
Type: MirrorStandardQueryParameters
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

### System.String
The ID of the attachment.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The ID of the timeline item the attachment belongs to.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

