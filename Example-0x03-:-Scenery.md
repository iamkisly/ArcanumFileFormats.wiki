004026 - Scenery.pro

```hex
77 00 00 00 | OBJ_HEADER
FF FF 00 00 | OBJ_TYPE -> PROTOTYPE
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | NULL
01 00 00 00 A2 3F BA 00 BA 0F 00 00 02 00 00 00 9A 3F BA 00 98 E1 B7 49 | GUID -> PROTO_ID (BA 0F 00 00)
03 00 00 00 | TYPE
01 30 E4 64 02 00 00 00 00 00 00 00 | FLAGS

40 00 00 40 | obj_f_current_aid
00 | obj_f_location
00 00 00 00 | obj_f_offset_x
00 00 00 00 | obj_f_offset_y
FF FF FF FF | obj_f_shadow

01 ? obj_f_overlay_fore
04 00 00 00 07 00 00 00 02 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 7F 00 00 00 00 00 00 00 

01 ? obj_f_overlay_back
04 00 00 00 07 00 00 00 03 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 7F 00 00 00 00 00 00 00 

01 ? obj_f_underlay
04 00 00 00 04 00 00 00 00 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 0F 00 00 00 00 00 00 00 

00 00 00 00 | obj_f_blit_flags
FF FF FF 00 | obj_f_blit_color
FF 00 00 00 | obj_f_blit_alpha
64 00 00 00 | obj_f_blit_scale
12 00 00 00 | obj_f_light_flags
00 00 98 90 | obj_f_light_aid
FF FF FF 00 | obj_f_light_color

00 ? obj_f_overlay_light_flags

01 ? obj_f_overlay_light_aid
04 00 00 00 04 00 00 00 01 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 0F 00 00 00 00 00 00 00 

00 ? obj_f_overlay_light_color

00 08 40 00 | obj_f_flags
00 00 00 00 | obj_f_spell_flags
00 00 00 00 | obj_f_blocking_mask
40 06 00 00 | obj_f_name
A6 0F 00 00 | obj_f_description
40 00 00 40 | obj_f_aid
FF FF FF FF | obj_f_destroyed_aid
00 00 00 00 | obj_f_AC
2C 01 00 00 | obj_f_hp_pts
00 00 00 00 | obj_f_hp_adj
00 00 00 00 | obj_f_hp_damage
02 00 00 00 | obj_f_material

01 | obj_f_resistance_idx
04 00 00 00 03 00 00 00 04 00 00 00 
0A 00 00 00 14 00 00 00 64 00 00 00 
02 00 00 00 0D 00 00 00 00 00 00 00 

00 | obj_f_scripts_idx
00 00 00 00 | obj_f_sound_effect
03 00 00 00 | obj_f_category
00 | obj_f_pad_ias_1
00 | obj_f_pad_i64as_1

00 00 00 00 | obj_f_scenery_flags
00 | obj_f_scenery_whos_in_me
00 00 00 00 | obj_f_scenery_respawn_delay
00 00 00 00 | obj_f_scenery_pad_i_2
00 | obj_f_scenery_pad_ias_1
00 | obj_f_scenery_pad_i64as_1
```