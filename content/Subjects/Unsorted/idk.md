---

database-plugin: basic

---

```yaml:dbfolder
name: new database
description: new description
columns:
  __file__:
    key: __file__
    id: __file__
    input: markdown
    label: File
    accessorKey: __file__
    isMetadata: true
    skipPersist: false
    isDragDisabled: false
    csvCandidate: true
    position: 0
    isHidden: false
    sortIndex: -1
    isSorted: false
    isSortedDesc: false
    config:
      enable_media_view: true
      link_alias_enabled: true
      media_width: 100
      media_height: 100
      isInline: true
      task_hide_completed: true
      footer_type: none
      persist_changes: false
      wrap_content: false
  Size:
    input: text
    accessorKey: Size
    key: Size
    id: Size
    label: Size
    position: 100
    skipPersist: false
    isHidden: false
    sortIndex: -1
    config:
      enable_media_view: true
      link_alias_enabled: true
      media_width: 100
      media_height: 100
      isInline: false
      task_hide_completed: true
      footer_type: none
      persist_changes: false
  Nucleus:
    input: text
    accessorKey: Nucleus
    key: Nucleus
    id: Nucleus
    label: Nucleus
    position: 100
    skipPersist: false
    isHidden: false
    sortIndex: -1
    config:
      enable_media_view: true
      link_alias_enabled: true
      media_width: 100
      media_height: 100
      isInline: false
      task_hide_completed: true
      footer_type: none
      persist_changes: false
  NC-Ratio:
    input: text
    accessorKey: NC-Ratio
    key: NC-Ratio
    id: NC-Ratio
    label: NC-Ratio
    position: 100
    skipPersist: false
    isHidden: false
    sortIndex: -1
    config:
      enable_media_view: true
      link_alias_enabled: true
      media_width: 100
      media_height: 100
      isInline: false
      task_hide_completed: true
      footer_type: none
      persist_changes: false
  Cytoplasm:
    input: text
    accessorKey: Cytoplasm
    key: Cytoplasm
    id: Cytoplasm
    label: Cytoplasm
    position: 100
    skipPersist: false
    isHidden: false
    sortIndex: -1
    config:
      enable_media_view: true
      link_alias_enabled: true
      media_width: 100
      media_height: 100
      isInline: false
      task_hide_completed: true
      footer_type: none
      persist_changes: false
config:
  remove_field_when_delete_column: false
  cell_size: normal
  sticky_first_column: false
  group_folder_column: 
  remove_empty_folders: false
  automatically_group_files: false
  hoist_files_with_empty_attributes: true
  show_metadata_created: false
  show_metadata_modified: false
  show_metadata_tasks: false
  show_metadata_inlinks: false
  show_metadata_outlinks: false
  show_metadata_tags: false
  source_data: query
  source_form_result: "FROM #rbc and #stagenSORT choice(file.name = \"Pronormoblast\", \"1\", choice(file.name = \"Basophilic Normoblast\", \"2\", choice(file.name = \"Polychromatic Normoblast\", \"3\", choice(file.name = \"Orthochromic Normoblast\", \"4\", choice(file.name = \"Polychromatic Erythrocyte\", \"5\", \"6\"))))) ASC"
  source_destination_path: /
  row_templates_folder: /
  current_row_template: 
  pagination_size: 10
  font_size: 16
  enable_js_formulas: false
  formula_folder_path: /
  inline_default: false
  inline_new_position: last_field
  date_format: yyyy-MM-dd
  datetime_format: "yyyy-MM-dd HH:mm:ss"
  metadata_date_format: "yyyy-MM-dd HH:mm:ss"
  enable_footer: false
  implementation: default
filters:
  enabled: true
  conditions:
      - field: tags
        operator: CONTAINS
        value: "rbc"
        type: text
      - field: tags
        operator: CONTAINS
        value: "stage"
        type: text
```dataview
TABLE Size, NC-Ratio as "NC Ratio", Nucleus, Cytoplasm
FROM #rbc and #stage
SORT choice(file.name = "Pronormoblast", "1", choice(file.name = "Basophilic Normoblast", "2", choice(file.name = "Polychromatic Normoblast", "3", choice(file.name = "Orthochromic Normoblast", "4", choice(file.name = "Polychromatic Erythrocyte", "5", "6"))))) ASC
```
  source_destination_path: /
  row_templates_folder: /
  current_row_template: 
  pagination_size: 10
  font_size: 16
  enable_js_formulas: false
  formula_folder_path: /
  inline_default: false
  inline_new_position: last_field
  date_format: yyyy-MM-dd
  datetime_format: yyyy-MM-dd HH:mm:ss
  metadata_date_format: yyyy-MM-dd HH:mm:ss
  enable_footer: false
  implementation: default
```