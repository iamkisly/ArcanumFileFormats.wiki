006049 - Weapon.pro

```hex
77 00 00 00 | OBJ_HEADER
FF FF 00 00 | OBJ_TYPE -> PROTOTYPE
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | NULL
01 00 00 00 12 41 BA 00 A1 17 00 00 02 00 00 00 0A 41 BA 00 E1 9E 1A 54 | GUID -> PROTO_ID (A1 17 00 00)
05 00 00 00 | TYPE 
01 00 E0 24 03 00 00 00 54 19 00 00 B3 EA 13 00 | FLAGS

80 00 08 60 | obj_f_current_aid
00 | obj_f_location
00 00 00 00 | obj_f_offset_x
00 00 00 00 | obj_f_offset_y
FF FF FF FF | obj_f_shadow

01 ? obj_f_overlay_fore
04 00 00 00 07 00 00 00 02 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 7F 00 00 00 00 00 00 00 

01 ? obj_f_overlay_back
04 00 00 00 07 00 00 00 01 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 7F 00 00 00 00 00 00 00 

01 ? obj_f_underlay
04 00 00 00 04 00 00 00 04 00 00 00 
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
04 00 00 00 04 00 00 00 03 00 00 00 
FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
02 00 00 00 0F 00 00 00 00 00 00 00 

00 ? obj_f_overlay_light_color

34 04 00 00 | obj_f_flags
00 00 00 00 | obj_f_spell_flags
00 00 00 00 | obj_f_blocking_mask
D0 07 00 00 | obj_f_name
8D 17 00 00 | obj_f_description
80 00 08 60 | obj_f_aid
FF FF FF FF | obj_f_destroyed_aid
00 00 00 00 | obj_f_AC
32 00 00 00 | obj_f_hp_pts
00 00 00 00 | obj_f_hp_adj
00 00 00 00 | obj_f_hp_damage
05 00 00 00 | obj_f_material
00 | obj_f_resistance_idx
00 | obj_f_scripts_idx
A0 0F 00 00 | obj_f_sound_effect
01 00 00 00 | obj_f_category
00 | obj_f_pad_ias_1
00 | obj_f_pad_i64as_1

00 00 00 00 | obj_f_item_flags
00 14 00 00 | obj_f_item_parent
00 00 00 00 | obj_f_item_weight
00 14 00 00 | obj_f_item_magic_weight_adj
00 00 00 00 | obj_f_item_worth
00 80 10 08 | obj_f_item_mana_store
60 00 00 00 | obj_f_item_inv_aid
00 | obj_f_item_inv_location
80 20 08 60 | obj_f_item_use_aid_fragment
00 00 00 00 | obj_f_item_magic_tech_complexity
00 00 00 00 | obj_f_item_discipline
8D 17 00 00 | obj_f_item_description_unknown
8D 17 00 00 | obj_f_item_description_effects
10 27 00 00 | obj_f_item_spell_1
10 27 00 00 | obj_f_item_spell_2
10 27 00 00 | obj_f_item_spell_3
10 27 00 00 | obj_f_item_spell_4
10 27 00 00 | obj_f_item_spell_5
00 00 00 00 | obj_f_item_spell_mana_store
00 00 00 00 | obj_f_item_ai_action
00 00 00 00 | obj_f_item_pad_i_1
00 | obj_f_item_pad_ias_1
00 | obj_f_item_pad_i64as_1

1A 00 00 00 | obj_f_weapon_flags
80 20 08 60 | obj_f_weapon_paper_doll_aid
00 00 00 00 | obj_f_weapon_bonus_to_hit
00 00 00 00 | obj_f_weapon_magic_hit_adj
01 | obj_f_weapon_damage_lower_idx
04 00 00 00 02 00 00 00 00 00 00 00 
01 00 00 00 01 00 00 00 
02 00 00 00 11 00 00 00 00 00 00 00 
01 | obj_f_weapon_damage_upper_idx
04 00 00 00 02 00 00 00 05 00 00 00 
04 00 00 00 02 00 00 00 
02 00 00 00 11 00 00 00 00 00 00 00 
00 | obj_f_weapon_magic_damage_adj_idx
0A 00 00 00 | obj_f_weapon_speed_factor
00 00 00 00 | obj_f_weapon_magic_speed_adj
01 00 00 00 | obj_f_weapon_range
00 00 00 00 | obj_f_weapon_magic_range_adj
03 00 00 00 | obj_f_weapon_min_strength
00 00 00 00 | obj_f_weapon_magic_min_strength_adj
10 27 00 00 | obj_f_weapon_ammo_type
00 00 00 00 | obj_f_weapon_ammo_consumption
FF FF FF FF | obj_f_weapon_missile_aid
FF FF FF FF | obj_f_weapon_visual_effect_aid
02 00 00 00 | obj_f_weapon_crit_hit_chart
00 00 00 00 | obj_f_weapon_magic_crit_hit_chance
00 00 00 00 | obj_f_weapon_magic_crit_hit_effect
00 00 00 00 | obj_f_weapon_crit_miss_chart
00 00 00 00 | obj_f_weapon_magic_crit_miss_chance
00 00 00 00 | obj_f_weapon_magic_crit_miss_effect
00 00 00 00 | obj_f_weapon_pad_i_1
00 00 00 00 | obj_f_weapon_pad_i_2
00 | obj_f_weapon_pad_ias_1
00 | obj_f_weapon_pad_i64as_1
```