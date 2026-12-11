# Force Navigator Reloaded Options JSON Reference

This document explains each key in the Settings JSON shown on the extension options page.

`AutoLogin`: Enables optional My Domain auto-login on supported Salesforce login pages, including username-first prompts, for already authorized orgs. While enabled, `Extension > Authorize` requests the OAuth scope `web`. Default: `false`.

`CommandPalette`: Controls command palette presentation.

`CommandPalette.ShowUsage`: Shows positive command usage counts in the command palette. Default: `true`.

`ReviewCommand`: Controls whether the in-palette Chrome Web Store review request command can appear after the user has enough extension activity.

`ReviewCommand.Enabled`: Allows `Extension > Review Force Navigator Reloaded` to appear when usage eligibility is met. The command sets this to `false` after opening the review page. Default: `true`.

`Commands`: Root object for command-source visibility toggles.

`Commands.SetupBased`: Controls Setup menu command groups.

`Commands.SetupBased.Setup`: Includes standard Setup navigation commands. Default: `true`.

`Commands.SetupBased.PersonalSettings`: Includes Personal Settings navigation commands. Default: `true`.

`Commands.SetupBased.ServiceSetup`: Includes Service Setup navigation commands. Default: `false`.

`Commands.EntityDefinition`: Controls metadata/object-related command groups.

`Commands.EntityDefinition.CustomMetadata`: Includes custom metadata type commands. Default: `true`.

`Commands.EntityDefinition.CustomSetting`: Includes custom setting definition and data commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType`: Controls SObject-related sub-groups.

`Commands.EntityDefinition.SObjectEntityType.SObjectFieldsAndRelationships`: Includes object fields and relationships commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType.PageLayouts`: Includes object page layout commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.LightningPages`: Includes object Lightning page commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType.ButtonsLinksActions`: Includes object buttons, links, and actions commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType.CompactLayouts`: Includes object compact layout commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.FieldSets`: Includes object field set commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.Limits`: Includes object limit commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.RecordTypes`: Includes object record type commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType.RelatedLookupFilters`: Includes object related lookup filter commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.MySearchLayouts`: Includes object search layout commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.ObjectAccess`: Includes object access commands. Default: `false`.

`Commands.EntityDefinition.SObjectEntityType.ApexTriggers`: Includes object Apex trigger commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType.FlowTriggers`: Includes object flow trigger commands. Default: `true`.

`Commands.EntityDefinition.SObjectEntityType.ValidationRules`: Includes object validation rule commands. Default: `true`.

`Commands.FlowDefinition`: Controls flow-related command groups.

`Commands.FlowDefinition.Definition`: Includes flow definition commands. Default: `true`.

`Commands.FlowDefinition.Latest`: Includes commands for latest flow version. Default: `true`.

`Commands.FlowDefinition.Active`: Includes commands for active flow version. Default: `false`.

`Commands.ApexClass`: Includes unmanaged Apex class Setup detail commands. Default: `false`.

`Commands.ApexTrigger`: Includes unmanaged Apex trigger Setup detail commands grouped by their SObject. Default: `false`.

`Commands.ExperienceSite`: Includes Digital Experience Workspace commands for non-archived sites and Builder commands when matching site metadata is available. Default: `true`.

`Commands.LightningApplication`: Includes Lightning app navigation commands. Default: `true`.

`Commands.PermissionSet`: Includes Permission Set commands. Default: `true`.

`Commands.PermissionSetGroup`: Includes Permission Set Group commands. Default: `true`.

`Commands.Users`: Includes active user navigation commands. Default: `true`.

`Commands.LoginAs`: Includes Login As commands for active standard users. While enabled, `Extension > Authorize` requests the OAuth scope `web`, which Login As needs to open the private session. If the stored grant lacks `web`, the palette also offers `Extension > Authorize`. Default: `true`.
