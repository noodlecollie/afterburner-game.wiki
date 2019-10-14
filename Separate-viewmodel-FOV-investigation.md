The client's FOV is set by the server using the `fov` command, which is handled on the client by `CHud::MsgFunc_SetFOV()`. If the server does not require a specific FOV, the value of the `default_fov` client cvar is used instead.

When the engine client wishes to send a command packet to the server (in `CL_SendCmd()`), it calls `CL_CreateCmd()`. This gets an update of relevant client data using `cldll_func_t::pfnUpdateClientData()`, which calls through to `CHud::UpdateClientData()`. This call is used by the HUD to set `client_data_t::fov` appropriately. The resulting value is set in `scr_fov`, within the global `client_t` struct named `cl`.

`scr_fov` is used within `V_SetupRefDef()`: it is bounded between 10 and 150 degrees, and used as the screen X FOV. Y is calculated from this, depending on the screen aspect ratio. This is then stored in the global `cl` struct again.

EDIT: The following code at the end of `R_RenderScene()` (while commenting out the existing call to `R_DrawViewModel()` in `R_DrawEntitiesOnList()`) causes weapon models to be rendered more naturally:

``` c
RI.refdef.fov_x = 90;
RI.refdef.fov_y = V_CalcFov( &RI.refdef.fov_x, RI.refdef.viewport[2], RI.refdef.viewport[3] );
if( glState.wideScreen && r_adjust_fov->integer )
{
	V_AdjustFov( &cl.refdef.fov_x, &cl.refdef.fov_y, cl.refdef.viewport[2], cl.refdef.viewport[3], false );
}
R_SetupFrustum();
R_SetupGL();
R_DrawViewModel();
R_EndGL();
```

An FOV of 90 is the default, so why the weapon models don't look like this in the first place is a mystery to me. I think I need to backport these changes from the "updated engine" (once I find out where that is) before we go any further with this.