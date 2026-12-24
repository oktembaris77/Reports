# Placement and validation condition index

Static source index. A listed branch requires a caller-specific check to establish coverage.

## house/furnishings.py

### _desk_setup

- 350: `result is None`

### setup_from_space_rand

- 433: `region.area < 10.0`
- 438: `region.area >= 24.0`

## house/openings.py

### parse_openings

- 59: `not isinstance(payload, list) or not all((isinstance(item, dict) for item in payload))`
- 62: `raise ValueError('Openings must be a list of objects')`
- 64: `len({opening.wall for opening in result}) != len(result)`
- 65: `raise ValueError('Only one explicit opening per wall is supported')`

## house/unfurnished.py

### _door_walls

- 384: `leaves`

### _open_door_rand

- 425: `target_angle_deg is None`
- 438: `exact_direction`
- 447: `ccol.intersection_test(obstacles, door)`
- 449: `return None`
- 452: `target_angle_deg == 0`
- 453: `return 0.0`
- 455: `angle_deg is None`
- 457: `return None`

### _open_doors_rand

- 504: `angle_deg is not None`
- 507: `side.plane.wall_index != wall_index`

### _filler_section

- 546: `len({plane.room_index for (plane, _point) in group}) == 1`
- 547: `return None`
- 556: `hull.geom_type != 'Polygon'`
- 557: `return None`

### _shell_fillers

- 594: `section is None`

### _end_shift

- 632: `abs(turn) < 0.001`
- 633: `return 0.0`
- 634: `turn > 0`

### _join_room_corners

- 685: `_turn(plane, following) > -0.001`

### _house_skylights_rand

- 792: `len(centers) == 0`
- 802: `grid.light is not None`

### _house_light_bars_rand

- 823: `len(centers) == 0`

### _configured_exterior_opening

- 872: `spec.kind == 'door'`
- 924: `len(cutout.aliases) != 1`
- 925: `raise ValueError(f'Configured {spec.kind} could not be placed on wall {spec.wall}')`

### _finish_configured_openings

- 945: `spec.kind == 'door'`
- 959: `angle is None`
- 960: `raise ValueError(f'Configured door swing is blocked on wall {index}')`

### house_walls_rand

- 1011: `materials is None`
- 1029: `shared_window.light is not None`
- 1048: `plane.length < feature_min_width`
- 1062: `index not in exterior_by_index`
- 1063: `raise ValueError(f'No exterior wall with index {index}')`
- 1071: `spec is not None`
- 1074: `opening_specs is not None or plane.length < feature_min_width`

### house_unfurnished_rand

- 1180: `floor_materials is None`
- 1184: `wall_materials is None`
- 1188: `height is None`
- 1190: `boundary_rings is not None`
- 1191: `room_count is not None and room_count != 1`
- 1192: `raise ValueError('An explicit single-room outline requires room_count=1')`
- 1197: `room_count is None`

## placement/__init__.py

## placement/bathroom_validation.py

### bathtub_side_clear

- 24: `not room.covers(shapely.Point(*center_world.xy).buffer(0.249))`
- 28: `not ccol.box_intersection_test(obstacles, transform, (0.5, 0.5, 1.6))`
- 29: `return True`
- 30: `return False`

### validate_bathroom

- 44: `require_wet_area`
- 52: `key in ('bathroom_sink', 'toilet')`
- 54: `not objects`

## placement/bedroom_validation.py

### validate_bedroom

- 44: `groups.get('floor')`
- 91: `not any((check.rule == rule for check in checks))`

## placement/collision.py

### _is_collidable_object

- 47: `data is None`
- 48: `return False`
- 49: `not hasattr(data, 'vertices') or not hasattr(data, 'polygons')`
- 50: `return False`
- 51: `return True`

### _mesh_from_object

- 69: `vertices.shape[0] == 0`
- 70: `raise ValueError(f'{obj.item().name} has no vertices')`
- 73: `len(loop_triangles) == 0`
- 74: `raise ValueError(f'{obj.item().name} has no loop triangles')`
- 89: `n_removed > 0`

### _assert_rigid

- 113: `err > tol`
- 114: `raise ValueError(f'object {obj.item().name!r} has non-unit scale/shear in matrix_world (|R^T R - I|_inf = {err:.3g}); apply scale to mesh data (e.g. `bpy.ops.object.transform_apply`) before adding to CollisionSet')`

### _register_object

- 132: `name in manager._objs`

### _sync_transforms

- 156: `col_obj is None`
- 160: `last_T is None or not np.array_equal(last_T, T)`
- 165: `any_changed`

### collision_set

- 190: `not _is_collidable_object(obj)`
- 196: `mesh_id not in mesh_colliders`
- 204: `fcl_geom is None`

### intersection_test

- 229: `n_colliders(col) == 0`
- 230: `return False`
- 231: `not _is_collidable_object(obj)`
- 232: `return False`
- 240: `geom is None`
- 244: `return False`
- 248: `fcl_geom is None`

### box_intersection_test

- 268: `n_colliders(col) == 0`
- 269: `return False`

### any_self_collision

- 286: `n_colliders(col) < 2`
- 287: `return False`

### raycast

- 297: `n_colliders(col) == 0`
- 308: `mesh is None`
- 316: `not meshes`

## placement/culling.py

### keep_non_colliding

- 37: `item is None`
- 40: `ccol.intersection_test(colliders, mesh)`

### keep_unobstructed

- 71: `item is None`
- 77: `_collider_blocks_segment(center[:2], (bmin[:2] + bmax[:2]) / 2, colliders)`

### place_surrounding

- 108: `ccol.any_self_collision(arrangement)`
- 109: `return None`
- 111: `len(kept) < min_kept`
- 112: `return None`
- 116: `result is None`

## placement/dining_validation.py

### chair_pullback_clear

- 42: `not room.buffer(0.01).covers(swept)`
- 43: `return False`

### validate_diningroom

- 77: `groups.get('floor')`

## placement/distribute.py

### _copy_modifier

- 29: `prop.is_readonly or prop.identifier in _MODIFIER_SKIP_PROPS`
- 32: `src.type != 'NODES'`

### _templates_by_stem

- 48: `stem in by_stem`
- 49: `raise ValueError(f'templates share mesh datablock stem {stem!r}')`

### propagate_modifiers_to_instances

- 62: `template is None`
- 63: `raise ValueError(f'alias mesh stem {stem!r} matches no template')`

### _origin_relative_extents

- 126: `not isinstance(obj, pf.MeshObject)`

### _sample_non_colliding

- 157: `not ccol.intersection_test(colliders, obj)`

### distribute_in_bbox

- 190: `check and isinstance(obj, pf.MeshObject)`

## placement/kitchen_validation.py

### validate_kitchen

- 32: `equipped`
- 56: `support`

## placement/object_controls.py

### read_object_controls

- 24: `not isinstance(data, dict) or set(data) - {'source', 'lock', 'counts'}`
- 25: `raise ObjectControlError('Expected source, lock and counts in the control file')`
- 27: `not isinstance(locks, list) or not all((isinstance(key, str) for key in locks))`
- 28: `raise ObjectControlError('Lock must be a list of instance IDs')`
- 29: `len(set(locks)) != len(locks)`
- 30: `raise ObjectControlError('Duplicate instance lock')`
- 32: `not isinstance(counts, dict) or any((type(n) is not int or n < 0 for n in counts.values()))`
- 35: `raise ObjectControlError('Counts must map categories to nonnegative integers')`
- 37: `locks and (not isinstance(source, str))`
- 38: `raise ObjectControlError('A source .blend is required for locks')`

### _source_objects

- 52: `raise ObjectControlError(f'Could not resolve locked instances: {exc}') from exc`

### _check_candidate

- 56: `source.type != 'MESH' or source.parent or source.children`
- 57: `raise ObjectControlError('Only independent mesh objects can be locked')`
- 58: `target.parent or target.children`
- 59: `raise ObjectControlError('The replacement has a dependent object hierarchy')`
- 60: `source.get('infinigen_support_instance_id')`
- 61: `raise ObjectControlError('Supported objects require a locked dependency')`
- 64: `floors`
- 68: `not footprint_inside(region, pf.MeshObject(source))`
- 69: `raise ObjectControlError('Locked footprint is outside the requested room')`
- 71: `colliders`
- 75: `ccol.intersection_test(obstacles, pf.MeshObject(source))`
- 76: `raise ObjectControlError('Locked placement intersects current geometry')`

### apply_object_controls

- 86: `conflicts`
- 87: `raise ObjectControlError(f'Exact object counts unavailable: {conflicts}')`
- 88: `not controls['locks']`
- 98: `row is None or row['category'] != old['category'] or row['object_name'] in used`
- 111: `row is None or row['collider_only'] or old['collider_only']`
- 112: `raise ObjectControlError(f"No replaceable object for {old['instance_id']}")`
- 119: `any((name not in available.objects for name in names))`
- 120: `raise ObjectControlError('A locked object is absent from the source .blend')`
- 125: `raise ObjectControlError(str(exc)) from exc`
- 128: `obj is None or obj.get('infinigen_instance_id') != old['instance_id']`
- 129: `raise ObjectControlError('The source Blender identity differs from its metadata')`
- 137: `key in data`
- 146: `colliders`

## placement/office_validation.py

### validate_office

- 45: `'mixed_office' in groups`
- 49: `groups.get('floor')`

## placement/polygon_clearance.py

### passage_regions

- 32: `not isfinite(width) or width <= 0`
- 33: `raise ValueError('Passage width must be finite and positive')`

## placement/quality.py

### _coffee_table_preference

- 56: `candidates`

### score_livingroom

- 106: `validation['status'] == 'N/A'`
- 139: `tv_checks`

## placement/retry.py

### repeat_attempts

- 34: `attempts < 1`
- 35: `raise ValueError(f'repeat_attempts needs attempts >= 1, got {attempts}')`
- 39: `res is not None`
- 41: `(child := kwargs.get('child'))`
- 42: `isinstance(child, pf.MeshObject)`
- 44: `return None`

## placement/snap.py

### snap_to_plane

- 61: `constraint_axis is None`
- 101: `child_axis != parent_axis and (not overhang)`
- 115: `not overhang`

## placement/validation.py

### _seating_relationship_checks

- 61: `sofas`

### _decoration_support_checks

- 99: `support is not None and support.item() != obj.item()`
- 100: `name not in support_sets`

### _entrance_checks

- 118: `not doors`

### validate_livingroom

- 140: `'furniture' not in groups or not groups.get('floor')`
- 183: `walls.objs`
- 186: `len(bulky_colliders.objs) > 1`
- 214: `boundary_rings is not None`
- 233: `not any((check.rule == rule for check in checks))`

## room/bathroom_setup.py

### _toilet_against_wall_rand

- 166: `placed is None`

### _bathtub_components_valid

- 227: `ccol.intersection_test(colliders, tap_result.mesh)`
- 228: `return False`
- 231: `not back_face_grounded(result.mesh, wall_colliders, margin)`
- 232: `return False`
- 233: `ccol.intersection_test(component_colliders, result.mesh)`
- 234: `return False`
- 235: `return True`

### _bathtub_against_wall_rand

- 294: `placed is None`

### _bathroom_hardware_objects_rand

- 383: `not parents`
- 395: `placed is None`

### _bathroom_around_sink_rand

- 467: `not sinks or not toilets`

### bathroom_setup_rand

- 518: `wall_planes is None`
- 520: `bbox_min is None`
- 522: `bbox_max is None`
- 524: `colliders is None`

### bathroom_existing_sink_setup_rand

- 539: `bbox_min is None`
- 541: `bbox_max is None`
- 543: `colliders is None`

### _sink_unit_rand

- 691: `height is None`
- 693: `width is None`
- 695: `size is None`
- 697: `depth is None`

### bathroom_sink_setup_rand

- 885: `bbox_min is None`
- 887: `bbox_max is None`

### _wall_feature_attempt_rand

- 917: `grounded and clear`
- 920: `return None`

### _sink_extras_rand

- 943: `features is None`

### _placed_sink_setup_rand

- 997: `placed is None`

### bathroom_fixture_placement_valid

- 1087: `not back_face_grounded(fixture, wall_colliders, wall_margin)`
- 1088: `return False`

## room/bed_setup.py

### table_bedside_composite_rand

- 57: `dimensions is None`

### bed_dimensions_rand

- 86: `bbox_min is None or bbox_max is None`
- 94: `area is None`
- 96: `aspect is None`
- 100: `bbox_min is not None and bbox_max is not None`

### _generated_bed_rand

- 168: `not wall_planes`
- 173: `placed is not None`
- 176: `raise RejectedScene('Could not place bed against a wall')`

### bed_setup_rand

- 224: `furniture is None`
- 227: `dimensions is None`
- 230: `colliders is None`
- 233: `bed is None`
- 258: `wall_planes`
- 267: `placed is None`
- 270: `raise RejectedScene('Could not place bed against a wall')`
- 274: `mattress is not None`
- 277: `any((collision.intersection_test(colliders, obj) for obj in anchor_objects))`
- 278: `raise RejectedScene('Bed collides at its selected placement')`
- 331: `not pf.control.choice(lamp_rng, [(True, 0.5), (False, 0.5)])`
- 333: `table_mesh.item() not in kept`
- 360: `generated_bed and mattress is not None`

### bed_setup_multi_rand

- 412: `not setups`
- 413: `raise`

## room/bedroom_access.py

### bedroom_storage_acceptor

- 62: `not footprint_inside(region, candidate)`
- 63: `return False`
- 66: `not wardrobe_front_clear(candidate, available)`
- 67: `return False`

## room/cocktail_table_setup.py

## room/desk_setup.py

### _chair_pose_rand

- 45: `yaw_active`

### desk_setup_rand

- 121: `colliders is None`
- 133: `dimensions is None`
- 143: `wall_planes`
- 160: `desk_result is None`
- 161: `return None`
- 167: `require_monitor`
- 172: `require_monitor and (not monitors)`
- 173: `return None`
- 187: `chair_result is None`
- 188: `return None`

## room/dining_table_setup.py

### _place_in_free_floorspace

- 93: `region is not None and (not center_inside(region, mesh))`
- 94: `return False`

### arrange_dining_chairs

- 211: `include_ends`

### table_dining_with_chairs_rand

- 267: `colliders is None`
- 271: `dining_table is None`
- 289: `spacing is None`
- 292: `chair_tuck is None`
- 295: `margin is None`
- 298: `ends is None`
- 323: `ccol.any_self_collision(arrangement_colliders)`
- 324: `return None`
- 325: `any((ccol.intersection_test(colliders, chair_obj) for chair_obj in chairs))`
- 326: `return None`
- 330: `arrangement is None`
- 331: `raise RuntimeError('Could not generate a collision-free dining arrangement')`

### _table_dining_rectangular_rand

- 355: `max_x > max_y`

### _table_dining_circular_rand

- 365: `length is not None`

### table_dining_setup_rand

- 383: `bbox_min is None`
- 385: `bbox_max is None`
- 387: `colliders is None`
- 409: `check_pullback`

## room/kitchen_setup.py

### kitchen_module_array_rand

- 438: `pose is None`
- 440: `count is None`
- 442: `n_sinks is None`
- 444: `module_width is None`
- 446: `counter_depth is None`
- 448: `height is None`
- 450: `thickness is None`
- 452: `plinth is None`
- 454: `cabinet_material is None`
- 456: `countertop_material is None`
- 458: `modules is None`

### _upper_row_attempt_rand

- 666: `not _all_clear(uppers, colliders)`
- 667: `return None`

### _uppers_rand

- 698: `uppers is None`

### kitchen_cabinets_wall_setup_rand

- 754: `placed is None`

### island_setup_rand

- 920: `region is not None and (not center_inside(region, mesh))`
- 921: `return False`
- 937: `placed is None`

### kitchen_setup_rand

- 1064: `reserved_wall_planes is None`
- 1066: `wall_planes is None`
- 1068: `bbox_min is None`
- 1070: `bbox_max is None`
- 1072: `colliders is None`

## room/room.py

### room_walls_rand

- 270: `window_portal is not None`

### room_unfurnished_rand

- 451: `room_shape is not None or opening_specs is not None`
- 452: `dimensions is None`

### decorate_room_small_objects_rand

- 578: `nonstorage_collection is None`
- 582: `storage_collection is None`

### _decorate_hard_surface_clutter

- 666: `clutter_level == 0`

### _polygon_seating_acceptor

- 696: `region is None`
- 697: `return None`
- 701: `not all((footprint_inside(region, obj) for obj in visible))`
- 702: `return False`

### _livingroom_seating

- 753: `required_tables`
- 770: `retry_livingroom`
- 777: `not meshes or any((m.item().get('infinigen_custom_asset') != category for m in meshes))`
- 778: `return False`
- 780: `not required_tables`
- 786: `region is not None and sofa_attempt == 3 and (not has_sofas)`

### _polygon_storage_acceptor

- 811: `region is None`
- 812: `return None`
- 820: `not footprint_inside(region, candidate)`
- 821: `return False`

### room_livingroom_rand

- 865: `dimensions is None`
- 895: `mixed_office or pf.control.choice(rng_desk_active, [(False, 2.0), (True, 1.0)])`
- 896: `mixed_office`
- 902: `desk_setup is not None`
- 940: `clutter_level is not None and (not 0 <= clutter_level <= 100)`
- 941: `raise ValueError('clutter_level must be in 0–100')`
- 961: `clutter_level is None`
- 996: `clutter_level is not None`
- 1002: `desk_setup is not None`
- 1009: `mixed_office`
- 1013: `require_tv_viewing or score_layout`

### room_office_rand

- 1054: `dimensions is None`

### room_diningroom_rand

- 1093: `dimensions is None`
- 1112: `dining_access`

### room_bedroom_rand

- 1199: `dimensions is None`
- 1251: `required_storage`
- 1253: `enforce_bedroom_access`
- 1254: `room.boundary_rings is None`
- 1265: `enforce_bedroom_access`
- 1271: `return None`
- 1291: `sofa_setup is not None`
- 1318: `pf.control.choice(rng_desk_active, [(False, 1.0), (True, 1.0)])`
- 1324: `desk_setup is not None`
- 1332: `enforce_bedroom_access`
- 1333: `room.boundary_rings is None`
- 1339: `storage_setup is None`

### room_bathroom_rand

- 1451: `dimensions is None`
- 1470: `bathroom_access and (not bathroom_setup.named_objects['bathtub'])`
- 1483: `pf.control.choice(rng_storage_active, [(False, 1.0), (True, 1.0)])`

### room_kitchen_rand

- 1590: `dimensions is None`
- 1629: `equip_kitchen`

## room/shower_setup.py

### place_shower

- 67: `placed is None`

## room/sofa_setup.py

### tv_setup_wall_rand

- 130: `viewing_sofas is not None and (not viewing_sofas)`
- 144: `viewing_sofas is not None`

### _throw_pillows_rand

- 248: `sofa.mesh.item().get('infinigen_custom_asset')`

### sofa_setup_centered_rand

- 304: `bbox_min is None`
- 306: `bbox_max is None`
- 308: `colliders is None`
- 312: `not rug_objs`

### sofa_setup_wall_anchored_rand

- 333: `wall_planes is None`
- 336: `bbox_min is None`
- 338: `colliders is None`
- 340: `standalone_walls`
- 356: `not wall_sofas`
- 367: `not rugs`

### sofa_setup_wall_rand

- 576: `wall_planes is None`
- 579: `bbox_min is None`
- 581: `colliders is None`
- 583: `standalone_walls`
- 612: `not sofa_objs`
- 623: `compact and (not {'coffee_table', 'side_table'} & requested.keys())`
- 640: `'side_table' in requested`
- 649: `'coffee_table' in requested`

## room/wall_storage_setup.py

### wall_storage_setup_rand

- 46: `wall_planes is None`
- 49: `colliders is None`
- 51: `standalone_walls`
- 71: `accept_layout is not None`
- 87: `accept_layout is None`
- 89: `storage_obj is not None`
- 95: `accept_layout is None`
- 99: `not storage_objects and storage[0].mesh.item().get('infinigen_custom_asset') == 'storage'`
- 105: `ccol.intersection_test(colliders, candidate.mesh)`
- 107: `not back_face_grounded(candidate.mesh, wall_colliders, margin=0.05)`
- 109: `accept_layout is not None and (not accept_layout(candidate.mesh, []))`
- 114: `storage_objects`

## setup_utils.py

### jitter_object_rotation_rand

- 88: `not ccol.intersection_test(other_colliders, obj)`

### custom_mesh_result

- 129: `spec is None`
- 130: `return None`

### side_table_object_rand

- 137: `custom is not None`

### sofa_object_rand

- 153: `os.environ.get('INFINIGEN2_CUSTOM_SOFA')`

### storage_object_rand

- 172: `custom is not None`

### retry_place

- 233: `ccol.intersection_test(colliders, child.mesh)`
- 235: `accept_fn is not None and (not accept_fn(child.mesh))`
- 237: `rank_fn is None`
- 240: `score is not None and (best_score is None or score > best_score)`
- 243: `best_pose is not None`
- 247: `return None`

### snap_to_wall

- 259: `placement is None`
- 261: `margin is None`
- 263: `child_side is None`

### bbox_face_grounded

- 345: `np.linalg.norm(loc - samples_world[ri]) <= max_distance`

