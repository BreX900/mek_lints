
## 8.0.0

- Raised the minimum Dart SDK version to `3.13.0`.
- Enabled `async_return_with_no_await`, `empty_container_bodies`, `initialize_in_field_declaration`,
  `no_dynamic_casts`, `no_raw_types`, `simple_directive_paths`, `unnecessary_const_in_enum_constructor`,
  `unnecessary_primary_constructor_body`, `unnecessary_type_name_in_constructor`, and `use_declaring_parameters`
  as Dart warnings.
- Removed `avoid_futureor_void`, `avoid_null_checks_in_equality_operators`, `avoid_private_typedef_functions`,
  and `use_if_null_to_convert_nulls_to_bools` from the Dart lint configuration.

## 7.0.0
- enabled dart rules: `simplify_variable_pattern`, `var_with_no_type_annotation`
- enabled dart package rules: `remove_deprecations_in_breaking_versions`
- removed rules: `no_leading_underscores_for_library_prefixes```
- moved from dart to package rules: `package_api_docs`, `package_names`, `package_prefixed_library_names`, `parameter_assignments`
- moved from dart to flutter rules: `no_logic_in_create_state`

## 6.0.1
- removed rule: `unsafe_variance`

## 6.0.0
- enabled rules: `strict_top_level_inference`, `switch_on_type`, `unnecessary_async`, `unnecessary_ignore`,
  `unnecessary_unawaited`, `unsafe_variance`

## 5.0.0
- Enabled rules: `annotate_redeclares`, `avoid_futureor_void`, `missing_code_block_language_in_doc_comment`,
  `unintended_html_in_doc_comment`, `use_truncating_division`, `unnecessary_library_name`

## 4.0.0
- Enabled experimental rules: `invalid_case_patterns`, `unnecessary_null_checks`, 
 `use_late_for_private_fields_and_variables`, `use_super_parameters`
- Change error level for `avoid_positional_boolean_parameters` to `info`
- Removed `unnecessary_library_directive` rule

## 3.0.0
- Enabled almost all rules.
- Removed lints and flutter_lints packages.

## 2.0.0
- Updated SDK constraint to `>=3.0.0 <4.0.0`.
- Added new warnings: `avoid_unnecessary_containers`, `body_might_complete_normally_nullable`,
 `curly_braces_in_flow_control_structures`, `depend_on_referenced_packages`, `duplicate_export`, `file_names`,
 `override_on_non_overriding_member`, `prefer_const_declarations`, `prefer_final_locals`, `prefer_single_quotes`,
 `sort_child_properties_last`, `unnecessary_cast`, `use_super_parameters`
- Added new errors: `cast_from_null_always_fails`, `cast_from_nullable_always_fails`,
 `deprecated_colon_for_default_value`
- Added new flutter warnings: `use_colored_box`, `use_decorated_box`

## 0.3.0
- Updated `lints` and `flutter_lints` packages

## 0.2.0
- Added `avoid_return_types_on_setters: warning`
- Added `avoid_return_types_on_setters: warning`
- Added `iterable_contains_unrelated_type: error`
- Added `list_remove_unrelated_type: error`
- Added `always_declare_return_types: error`

## 0.1.0
- Added `unused_import: warning`
- Added `unawaited_futures: warning`

## 0.0.1
- Initial version.
