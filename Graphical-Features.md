Source Revitalize has a lot of new graphical features! Ranging from tiny to impressive!

SSAO (enabled by r_post_ssao) is an effect that makes screen space ambient occlusion, Please note this effect is extremly expensive and shouldnt really be used

DOF (enabled by ae_dof) Depth of field is an effect that makes screen blur when getting close to brushes, please note this uses ssao to work so wont work without

SSR (enabled by r_post_ssr) Screen Space Reflections is an effect to make realtime reflections, However they go away when looking away

CSM (enabled by r_csm) Cascaded Shadow Mapping is an advanced system to create realtime shadows from the sun, They are only for the sun and fade away at a distance for performance

PBR (always enabled) Physically based rendering is an effect for creating very realistic materials, They have lots of features Like modern engines do

Parallax Mapping (Enabled aslong as theres height map in alpha channel of normalmap) Parallax Mapping or as we use Parallax Occlusion Mapping is a modern effect for making materials look really realistic, As of now its pretty buggy and supports params of $PARALLAXDEPTH,$PARALLAXSCALING.$PARALLAXSTEP

Post Processing effects, (many different commands most with r_post) We have many Post Processing effects, Filmgrain,Lens Flare,Vignetting, And more, You can look through the code to find everyone

This is about the entire list of the main features!
