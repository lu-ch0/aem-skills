# Dialog Patterns for AEM Components

Patterns for creating AEM component dialogs following Adobe Experience League best practices.

## Table of Contents

- [Dialog Structure](#dialog-structure)
  - [File Location](#file-location)
  - [Basic Dialog Template](#basic-dialog-template)
  - [Multi-Tab Dialog Template](#multi-tab-dialog-template)
- [Field Types](#field-types)
  - [Textfield](#textfield)
  - [Textarea](#textarea)
  - [Rich Text Editor](#rich-text-editor)
  - [Checkbox](#checkbox)
  - [Select/Dropdown](#selectdropdown)
  - [Pathfield](#pathfield)
  - [File Upload (Non-Image Document)](#file-upload-non-image-document)
  - [Numberfield](#numberfield)
  - [Datepicker](#datepicker)
- [Multifield Patterns](#multifield-patterns)
  - [Simple Multifield (Single Value)](#simple-multifield-single-value)
  - [Composite Multifield (Multiple Fields per Item)](#composite-multifield-multiple-fields-per-item)
- [Sling Resource Merger - Quick Reference](#sling-resource-merger---quick-reference)
  - [Property Reference](#property-reference)
  - [Core Component Tab Names Reference](#core-component-tab-names-reference)
- [Dialog Clientlib (Custom Validation)](#dialog-clientlib-custom-validation)
  - [When to Create](#when-to-create)
  - [Adding to Dialog](#adding-to-dialog)
  - [Add CSS Classes to Fields](#add-css-classes-to-fields)
- [Property Naming Rules](#property-naming-rules)
- [Complete Example: Tiles List Dialog](#complete-example-tiles-list-dialog)

---

## Dialog Structure

### File Location
```
ui.apps/src/main/content/jcr_root/apps/[project]/components/{component-root}/{component-name}/_cq_dialog/.content.xml
```

If `component-root` is empty, use `.../components/{component-name}/_cq_dialog/.content.xml`.

### Basic Dialog Template
```xml
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:sling="http://sling.apache.org/jcr/sling/1.0"
    xmlns:granite="http://www.adobe.com/jcr/granite/1.0"
    xmlns:cq="http://www.day.com/jcr/cq/1.0"
    xmlns:jcr="http://www.jcp.org/jcr/1.0"
    xmlns:nt="http://www.jcp.org/jcr/nt/1.0"
    jcr:primaryType="nt:unstructured"
    jcr:title="{Component Display Name}"
    sling:resourceType="cq/gui/components/authoring/dialog">
    <content
        jcr:primaryType="nt:unstructured"
        sling:resourceType="granite/ui/components/coral/foundation/container">
        <items jcr:primaryType="nt:unstructured">
          <tabs jcr:primaryType="nt:unstructured"
              sling:resourceType="granite/ui/components/coral/foundation/tabs">
            <items jcr:primaryType="nt:unstructured">
              <properties jcr:primaryType="nt:unstructured"
                  jcr:title="Properties"
                  sling:resourceType="granite/ui/components/coral/foundation/fixedcolumns">
                <items jcr:primaryType="nt:unstructured">
                  <column jcr:primaryType="nt:unstructured"
                          sling:resourceType="granite/ui/components/coral/foundation/container">
                    <items jcr:primaryType="nt:unstructured">
                      <!-- Fields go here -->
                    </items>
                  </column>
                </items>
              </properties>
            </items>
          </tabs>
        </items>
    </content>
</jcr:root>
```

### Multi-Tab Dialog Template
```xml

<content
        jcr:primaryType="nt:unstructured"
        sling:resourceType="granite/ui/components/coral/foundation/container">
    <items jcr:primaryType="nt:unstructured">
        <tabs
                jcr:primaryType="nt:unstructured"
                sling:resourceType="granite/ui/components/coral/foundation/tabs"
                maximized="{Boolean}true">
            <items jcr:primaryType="nt:unstructured">
                <properties
                        jcr:primaryType="nt:unstructured"
                        jcr:title="Properties"
                        sling:resourceType="granite/ui/components/coral/foundation/container"
                        margin="{Boolean}true">
                    <items jcr:primaryType="nt:unstructured">
                        <columns
                                jcr:primaryType="nt:unstructured"
                                sling:resourceType="granite/ui/components/coral/foundation/fixedcolumns"
                                margin="{Boolean}true">
                            <items jcr:primaryType="nt:unstructured">
                                <column
                                        jcr:primaryType="nt:unstructured"
                                        sling:resourceType="granite/ui/components/coral/foundation/container">
                                    <items jcr:primaryType="nt:unstructured">
                                        <!-- Tab 1 Fields -->
                                    </items>
                                </column>
                            </items>
                        </columns>
                    </items>
                </properties>
                <tab2
                        jcr:primaryType="nt:unstructured"
                        jcr:title="Tab 2"
                        sling:resourceType="granite/ui/components/coral/foundation/container"
                        margin="{Boolean}true">
                    <items jcr:primaryType="nt:unstructured">
                        <columns
                                jcr:primaryType="nt:unstructured"
                                sling:resourceType="granite/ui/components/coral/foundation/fixedcolumns"
                                margin="{Boolean}true">
                            <items jcr:primaryType="nt:unstructured">
                                <column
                                        jcr:primaryType="nt:unstructured"
                                        sling:resourceType="granite/ui/components/coral/foundation/container">
                                    <items jcr:primaryType="nt:unstructured">
                                        <!-- Tab 2 Fields -->
                                    </items>
                                </column>
                            </items>
                        </columns>
                    </items>
                </tab2>
            </items>
        </tabs>
    </items>
</content>
```

---

## Field Types

### Textfield
```xml
<title
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
    fieldLabel="Title"
    fieldDescription="Enter the component title"
    emptyText="Enter title here"
    name="./title"
    required="{Boolean}true"/>
```

### Textarea
```xml
<description
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/textarea"
    fieldLabel="Description"
    name="./description"
    rows="5"/>
```

### Rich Text Editor
**Note:** Usually, there is an RTE in shared dialogs.
```xml
<richText
    jcr:primaryType="nt:unstructured"
    sling:resourceType="cq/gui/components/authoring/dialog/richtext"
    fieldLabel="Rich Text"
    name="./richText"
    useFixedInlineToolbar="{Boolean}true">
    <rtePlugins jcr:primaryType="nt:unstructured">
        <format jcr:primaryType="nt:unstructured" features="[bold,italic,underline]"/>
        <links jcr:primaryType="nt:unstructured" features="[modifylink,unlink]"/>
        <lists jcr:primaryType="nt:unstructured" features="[unordered,ordered]"/>
    </rtePlugins>
</richText>
```

### Checkbox
```xml
<showTitle
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/checkbox"
    text="Show Title"
    name="./showTitle"
    value="true"
    uncheckedValue="false"/>
```

### Select/Dropdown
```xml
<alignment
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/select"
    fieldLabel="Alignment"
    name="./alignment">
    <items jcr:primaryType="nt:unstructured">
        <left jcr:primaryType="nt:unstructured" text="Left" value="left"/>
        <center jcr:primaryType="nt:unstructured" text="Center" value="center"/>
        <right jcr:primaryType="nt:unstructured" text="Right" value="right"/>
    </items>
</alignment>
```

### Pathfield
```xml
<linkURL
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/pathfield"
    fieldLabel="Link URL"
    fieldDescription="Select or enter the link path"
    name="./linkURL"
    rootPath="/content"/>
```

### File Upload (Non-Image Document)
```xml
<document
    jcr:primaryType="nt:unstructured"
    sling:resourceType="cq/gui/components/authoring/dialog/fileupload"
    class="cq-droptarget"
    fieldLabel="Document"
    fieldDescription="Upload or select a document"
    fileNameParameter="./document/fileName"
    fileReferenceParameter="./document/fileReference"
    mimeTypes="[application/pdf,application/msword,application/vnd.openxmlformats-officedocument.wordprocessingml.document]"
    name="./document/file"
    title="Upload Document"
    uploadUrl="${suffix.path}"
    useHTML5="{Boolean}true"/>
```

For image authoring, use embedded Core Image patterns from `references/htl-patterns.md` instead of fileupload-driven image rendering.

### Numberfield
```xml
<maxItems
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/numberfield"
    fieldLabel="Maximum Items"
    name="./maxItems"
    min="1"
    max="100"
    step="1"/>
```

### Datepicker
```xml
<publishDate
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/datepicker"
    fieldLabel="Publish Date"
    name="./publishDate"
    type="datetime"
    displayedFormat="MMMM DD, YYYY"
    valueFormat="YYYY-MM-DD[T]HH:mm:ss.000Z"/>
```

> **Both `displayedFormat` and `valueFormat` are required.** Without `valueFormat`, the stored date format is unpredictable and may cause rendering issues. Use ISO 8601 for `valueFormat` to ensure consistent storage and retrieval.
> - `displayedFormat` — Format shown to the author in the dialog (e.g., `"MMMM DD, YYYY"`)
> - `valueFormat` — Format stored in JCR (e.g., `"YYYY-MM-DD[T]HH:mm:ss.000Z"`)

---

## Multifield Patterns

### Simple Multifield (Single Value)
```xml
<tags
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/multifield"
    fieldLabel="Tags"
    fieldDescription="Add one or more tags">
    <field
        jcr:primaryType="nt:unstructured"
        sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
        name="./tags"
        emptyText="Enter tag"/>
</tags>
```

### Composite Multifield (Multiple Fields per Item)
```xml
<list
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/multifield"
    composite="{Boolean}true"
    fieldLabel="List Items"
    fieldDescription="Add items to the list">
    <field
        jcr:primaryType="nt:unstructured"
        sling:resourceType="granite/ui/components/coral/foundation/container"
        name="./list">
        <items jcr:primaryType="nt:unstructured">
            <itemTitle
                jcr:primaryType="nt:unstructured"
                sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
                fieldLabel="Item Title"
                name="./title"/>
            <itemDescription
                jcr:primaryType="nt:unstructured"
                sling:resourceType="granite/ui/components/coral/foundation/form/textarea"
                fieldLabel="Item Description"
                name="./description"/>
            <itemImage
                jcr:primaryType="nt:unstructured"
                sling:resourceType="granite/ui/components/coral/foundation/form/pathfield"
                fieldLabel="Item Image"
                fieldDescription="Select image from DAM"
                name="./itemImage"
                rootPath="/content/dam"/>
        </items>
    </field>
</list>
```

**Key**: Use `composite="{Boolean}true"` for multiple fields per item.

---

## Sling Resource Merger - Quick Reference

When extending a component via `sling:resourceSuperType`, the dialog is automatically inherited. Use Sling Resource Merger properties to modify inherited content.

**For complete Sling Resource Merger guide including examples:** Load `references/extending-core-components.md`

### Property Reference

| Property | Type | Purpose |
|----------|------|---------|
| `sling:hideResource` | Boolean | Hide entire node (tab, field, container) |
| `sling:hideChildren` | String[] | Hide specific child nodes by name |
| `sling:hideProperties` | String[] | Remove inherited properties before merging |
| `sling:orderBefore` | String | Position this node before another sibling |

### Core Component Tab Names Reference

| Core Component | Tab Node Names |
|----------------|----------------|
| **List** (v4) | `listSettings`, `itemSettings` |
| **Teaser** (v2) | `properties`, `actions` |
| **Image** (v3) | `properties`, `features` |
| **Button** (v2) | `properties` |
| **Container** (v1) | `properties`, `policy` |
| **Tabs/Accordion** (v1) | `properties`, `accessibility` |

---

## Dialog Clientlib (Custom Validation)

### When to Create
Create a dialog clientlib when the user specifies conditional logic not already covered by shared authoring clientlibs:
- "Field B editable only if Field A is non-empty"
- "Show Field C when checkbox D is checked"

### Adding to Dialog
```xml
<jcr:root ...
    jcr:title="Component"
    sling:resourceType="cq/gui/components/authoring/dialog"
    extraClientlibs="[project].componentname.dialog">
```

### Add CSS Classes to Fields
```xml
<linkText
    jcr:primaryType="nt:unstructured"
    sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
    fieldLabel="Link Text"
    name="./linkText"
    granite:class="component-link-text"/>
```

---

## Property Naming Rules

- **MUST** use camelCase property names: `name="./authorName"`
- **MUST** prefix with `./` for component properties
- **MUST NOT** use reserved namespaces: `jcr:*`, `sling:*`, `cq:*`
- Property names map directly to Sling Model `@ValueMapValue` fields

---

## Complete Example: Tiles List Dialog

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:sling="http://sling.apache.org/jcr/sling/1.0"
    xmlns:granite="http://www.adobe.com/jcr/granite/1.0"
    xmlns:cq="http://www.day.com/jcr/cq/1.0"
    xmlns:jcr="http://www.jcp.org/jcr/1.0"
    xmlns:nt="http://www.jcp.org/jcr/nt/1.0"
    jcr:primaryType="nt:unstructured"
    jcr:title="Tiles List"
    sling:resourceType="cq/gui/components/authoring/dialog">
    <content
        jcr:primaryType="nt:unstructured"
        sling:resourceType="granite/ui/components/coral/foundation/fixedcolumns">
        <items jcr:primaryType="nt:unstructured">
            <column
                jcr:primaryType="nt:unstructured"
                sling:resourceType="granite/ui/components/coral/foundation/container">
                <items jcr:primaryType="nt:unstructured">
                    <listTitle
                        jcr:primaryType="nt:unstructured"
                        sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
                        fieldLabel="List Title"
                        fieldDescription="Enter the main title"
                        name="./listTitle"/>
                    <tiles
                        jcr:primaryType="nt:unstructured"
                        sling:resourceType="granite/ui/components/coral/foundation/form/multifield"
                        composite="{Boolean}true"
                        fieldLabel="Tiles">
                        <field
                            jcr:primaryType="nt:unstructured"
                            sling:resourceType="granite/ui/components/coral/foundation/container"
                            name="./tiles">
                            <items jcr:primaryType="nt:unstructured">
                                <tileTitle
                                    jcr:primaryType="nt:unstructured"
                                    sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
                                    fieldLabel="Tile Title"
                                    name="./title"/>
                                <tileDesc
                                    jcr:primaryType="nt:unstructured"
                                    sling:resourceType="cq/gui/components/authoring/dialog/richtext"
                                    fieldLabel="Tile Description"
                                    name="./description"
                                    useFixedInlineToolbar="{Boolean}true"/>
                                <tileLinkText
                                    jcr:primaryType="nt:unstructured"
                                    sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
                                    fieldLabel="Link Text"
                                    name="./linkText"/>
                                <tileLinkURL
                                    jcr:primaryType="nt:unstructured"
                                    sling:resourceType="granite/ui/components/coral/foundation/form/pathfield"
                                    fieldLabel="Link URL"
                                    name="./linkURL"
                                    rootPath="/content"/>
                            </items>
                        </field>
                    </tiles>
                </items>
            </column>
        </items>
    </content>
</jcr:root>
```
