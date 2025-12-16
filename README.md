# Rescue Spotlight mod by Bdbodger

Search Light base are spawned like this or added to map script does everything else

    local.light = spawn script_model targetname spotlight
    local.light model "miscobj/searchlightbase.tik"
    local.light.origin = ( 200 -210 239 )
    local.light.angles = ( 0 150 0 )
    local.light solid
    local.light.set = 1 
    local.light.group = 1 

one node must have targetname spotpath(set#)_(group#)
two spot's can have same group# but not set#
example:
one node named $spotpath1_1 one node named $spotpath2_1 on same path
but one base has set 1 group 1 and one base has set 2 group 1 both will follow same path

	local.ent1 = spawn info_splinepath "targetname" "spotpath1_1"
	local.ent1.origin = ( -714 -99 565 )

	local.ent2 = spawn info_splinepath
	local.ent2.origin = ( -688 109 553 )

	local.ent3 = spawn info_splinepath
	local.ent3.origin = ( -688 54 406 )

	local.ent4 = spawn info_splinepath "targetname" "spotpath2_1"
	local.ent4.origin = ( -688 54 406 )

	local.ent5 = spawn info_splinepath
	local.ent5.origin = ( -593 98 -86 )

	local.ent6 = spawn info_splinepath
	local.ent6.origin = ( -768 404 103 )

	local.ent1.target = local.ent2
	local.ent2.target = local.ent3
	local.ent3.target = local.ent4
	local.ent4.target = local.ent5
	local.ent5.target = local.ent6
	local.ent6.target = local.ent1 // forms loop back to local.ent1

	thread global/rescue_spotlight.scr

end