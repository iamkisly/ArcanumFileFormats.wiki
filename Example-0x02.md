003043 - Container.pro

```hex
77 00 00 00 | OBJ_HEADER
FF FF 00 00 | OBJ_TYPE -> PROTOTYPE
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | NULL
01 00 00 00 72 3E BA 00 E3 0B 00 00 02 00 00 00 6A 3E BA 00 4B 82 1F 6C | GUID -> PROTO_ID (E3 0B 00 00)
02 00 00 00 | TYPE
01 00 E4 20 01 00 00 00 01 00 00 00 | FLAGS

00 00 00 70 | obj_f_current_aid
00 | obj_f_location
00 00 00 00 | obj_f_offset_x
00 00 00 00 | obj_f_offset_y
FF FF FF FF | obj_f_shadow

01 ? obj_f_overlay_fore
04 00 00 00 07 00 00 00 03 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 7F 00 00 00 00 00 00 00 

01 ? obj_f_overlay_back
04 00 00 00 07 00 00 00 02 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 7F 00 00 00 00 00 00 00 

01 ? obj_f_underlay
04 00 00 00 04 00 00 00 01 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 0F 00 00 00 00 00 00 00 

00 00 00 00 | obj_f_blit_flags
FF FF FF 00 | obj_f_blit_color
FF 00 00 00 | obj_f_blit_alpha
64 00 00 00 | obj_f_blit_scale
00 00 00 00 | obj_f_light_flags
FF FF FF FF | obj_f_light_aid
FF FF FF 00 | obj_f_light_color

00 ? obj_f_overlay_light_flags

01 ? obj_f_overlay_light_aid
04 00 00 00 04 00 00 00 00 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 0F 00 00 00 00 00 00 00 

00 ? obj_f_overlay_light_color

30 44 40 00 | obj_f_flags
00 00 00 00 | obj_f_spell_flags
00 00 00 00 | obj_f_blocking_mask
B0 04 00 00 | obj_f_name
CF 0B 00 00 | obj_f_description
00 00 00 70 | obj_f_aid
FF FF FF FF | obj_f_destroyed_aid
00 00 00 00 | obj_f_AC
64 00 00 00 | obj_f_hp_pts
00 00 00 00 | obj_f_hp_adj
00 00 00 00 | obj_f_hp_damage
02 00 00 00 | obj_f_material
00 | obj_f_resistance_idx
00 | obj_f_scripts_idx
59 1F 00 00 | obj_f_sound_effect
00 00 00 00 | obj_f_category
00 | obj_f_pad_ias_1
00 | obj_f_pad_i64as_1

09 00 00 00 | obj_f_container_flags
00 00 00 00 | obj_f_container_lock_difficulty
00 00 00 00 | obj_f_container_key_id
00 00 00 00 | obj_f_container_inventory_num
00 | obj_f_container_inventory_list_idx
00 00 00 00 | obj_f_container_inventory_source
00 00 00 00 | obj_f_container_notify_npc
00 00 00 00 | obj_f_container_pad_i_1
00 00 00 00 | obj_f_container_pad_i_2
00 | obj_f_container_pad_ias_1
00 | obj_f_container_pad_i64as_1
```