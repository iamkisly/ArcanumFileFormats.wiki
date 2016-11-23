001020 - Wall.pro

hex
`    77 00 00 00 | OBJ_HEADER`
    `FF FF 00 00 | OBJ_TYPE -> PROTO`
    `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | NULL`
    `01 00 00 00 6A F3 5D 01 FC 03 00 00 02 00 00 00 00 00 00 00 BD 88 5D 4B | GUID -> PROTO_NUM (FC 03 00 00)`
    `00 00 00 00 | TYPE`
    `00 00 60 24 00 00 00 00 00 00 00 00 | FLAGS`
    `11 30 00 10 | obj_f_current_aid`
    `00 | obj_f_location`
    `00 00 00 00 | obj_f_offset_x`
    `00 00 00 00 | obj_f_offset_y`
    `FF FF FF FF | obj_f_shadow`
    
    `01 ? obj_f_overlay_fore `
    `04 00 00 00 07 00 00 00 00 00 00 00 `
    `FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF `
    `02 00 00 00 7F 00 00 00 00 00 00 00 `
    
    `01 ? obj_f_overlay_back`
    `04 00 00 00 07 00 00 00 01 00 00 00 `
    `FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF `
    `02 00 00 00 7F 00 00 00 00 00 00 00 `
    
    `01 ? obj_f_underlay`
    `04 00 00 00 04 00 00 00 03 00 00 00 `
    `FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF `
    `02 00 00 00 0F 00 00 00 00 00 00 00 `
    
    `00 00 00 00 | obj_f_blit_flags`
    `FF FF FF 00 | obj_f_blit_color`
    `FF 00 00 00 | obj_f_blit_alpha`
    `64 00 00 00 | obj_f_blit_scale`
    `00 00 00 00 | obj_f_light_flags`
    `FF FF FF FF | obj_f_light_aid`
    `FF FF FF 00 | obj_f_light_color`
    
    `00 ? obj_f_overlay_light_flags`
    
    `01 ? obj_f_overlay_light_aid`
    `04 00 00 00 04 00 00 00 02 00 00 00 `
    `FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF `
    `02 00 00 00 0F 00 00 00 00 00 00 00 `
    
    `00 ? obj_f_overlay_light_color`
    
    `00 40 00 00 | obj_f_flags`
    `00 00 00 00 | obj_f_spell_flags`
    `00 00 00 00 | obj_f_blocking_mask`
    `90 01 00 00 | obj_f_name`
    `E8 03 00 00 | obj_f_description`
    `11 30 00 10 | obj_f_aid`
    `FF FF FF FF | obj_f_destroyed_aid`
    `00 00 00 00 | obj_f_AC`
    `5E 01 00 00 | obj_f_hp_pts`
    `00 00 00 00 | obj_f_hp_adj`
    `00 00 00 00 | obj_f_hp_damage`
    `01 00 00 00 | obj_f_material`
    `00 | obj_f_resistance_idx`
    `00 | obj_f_scripts_idx`
    `00 00 00 00 | obj_f_sound_effect`
    `00 00 00 00 | obj_f_category`
    `00 | obj_f_pad_ias_1`
    `00 | obj_f_pad_i64as_1`
    `00 00 00 00 | obj_f_wall_flags`
    `00 00 00 00 | obj_f_wall_pad_i_1`
    `00 00 00 00 | obj_f_wall_pad_i_2`
    `00 | obj_f_wall_pad_ias_1`
    `00 | obj_f_wall_pad_i64as_1`
end