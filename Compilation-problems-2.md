
static PMT_status _xyz_init(PMT_dev_handle handle)
{
	struct PMT_app_XYZ_instance *instance = (struct PMT_app_XYZ_instance*)handle;
		
	instance->_app_state = APP_XYZ_STATE_NOT_READY;
	
	/* Call instance configuration */
	_app_xyz_init(handle);
	
	return PMT_ST_OK;
}