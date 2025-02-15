## Components

### Reactive form

| Name | Usage
| --- | ---
| [AddressInput](/Address-Input) | Form field \<bizdoc-address>
| TypeSelect | Form field mam to _Type_
| TypeAutocomplete | Form field map to _Type_ \<bizdoc-autocomplete type="parts"\>
| TimeInput | Form field
| CombinationPicker | Form field \<bizdoc-combination-picker formControlName="accountCode">
| CombinationPool | _Constraints_ \<bizdoc-combination-pool [formGroup]=form\>
| FileUpload | \<bizdoc-file-upload\>
| SignatureInput | \<bizdoc-signature\>

```html
<mat-form-field>
    <bizdoc-address formControlName="businessAddress"></bizdoc-address>
</mat-form-field>
```

### Guide tip

```html
<bizdoc-help-tip name="guide">
```

### Tooltip

```html
<div bizdocTooltip="Tooltip!"></div>
```

### Avatar

```html
<bizdoc-avatar [person]=person\>
```

## Services

Inject.

| Name | Usage
| --- | ---
| SessionService | Logged user info and available configuration
| [PanesRouter](./PanesRouter) | Navigate, open tab using OpenPolicy.Tab
| Popup | Open a popup. Inject POPUP_DATA.
| [AnalysisService](./AnalysisService) | Querying backend server cube.
| DataSourceService | Retrieve managed _Type_ values
| AccountService |  Get users info
| MailboxService | Mail related operations
| DocumentInfo | Open document preview.
| AttachmentInfo | Opening document attachment.
| CubeInfo | Open cube view or explore.
| ChatInfo | Start chat conversation.
| MapInfo | Service for showing a location in a map. Requires googleMaps settings.
| GuideService | Start a guide.
| TranslationService | Add and query internationalization resources, used with the _translate_ pipe

| Name | Usage
| --- | ---
| FormRef\<T>
| ReportRef\<T>
| PaneRef\<T>
| WidgetRef\<T>
| DocumentViewRef\<T>
| UtilityRef\<T>
| DesignerRef\<T>

## Pipes

| Name | Usage
| --- | ---
| TypeValuePipe | Translate _type_ value. Async
| UserNamePipe | Async
| StatePipe
| ActionPipe
| RolePipe
| FormPipe
| ArraySortPipe
| l18n

```html
<div *ngFor='let userId of userIds'>
  {{ userId | userName | async }}
</div>
```

#### Date & time

BizDoc [pipes](./Date-&-Time)
