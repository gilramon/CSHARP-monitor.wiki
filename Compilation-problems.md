static void _xyz_isr_data_handler(PMT_dev_handle handle)
{
	struct PMT_app_XYZ_instance *instance = (struct PMT_app_XYZ_instance*)handle;
	
	uint32_t isr_status = readreg(APP_ISR_STATUS);
	uint32_t data_rw_status = readreg(APP_DATA_STATUS);
	
	// Read status from function/register 
	if (data_rw_status == APP_DATA_STATUS)
	{
		if ((isr_status & _APP_DATA_MASK) && instance->_read_callback) 
		{
			instance->_app_state     = APP_XYZ_STATE_RECV;
			instance->_read_callback(instance->_read_arg);
		}
	}
	else
	{
		if ((isr_status & _APP_DATA_MASK) && instance->_write_callback) 
		{
			instance->_app_state     = APP_XYZ_STATE_SEND;
			instance->_write_callback(instance->_write_arg);
		}
	}
	
	    /* Transfer error */
    if (isr_status & (APP_XYZ_ERROR_RX_UNF | APP_XYZ_ERROR_RX_OVF | APP_XYZ_ERROR_TX_OVF | APP_XYZ_ERROR_NACK | CDNS_I2C_IXR_TO_MASK)) 
	{
        instance->_app_state     = APP_XYZ_STATE_IDLE;

        if (instance->_error_callback) 
		{
            if (isr_status & APP_XYZ_ERROR_RX_OVF) 
			{  /* Receive Overflow */
                instance->_error_callback(APP_XYZ_ERROR_RX_OVF, instance->_error_arg);
            }

            if (isr_status & APP_XYZ_ERROR_RX_UNF) 
			{  /* Receive Underflow */
                instance->_error_callback(APP_XYZ_ERROR_RX_UNF, instance->_error_arg);
            }

            if (isr_status & APP_XYZ_ERROR_TX_OVF) 
			{  /* Transmit Overflow */
                instance->_error_callback(APP_XYZ_ERROR_TX_OVF, instance->_error_arg);
            }

            if (isr_status & APP_XYZ_ERROR_NACK) 
			{    /* Not Acknowledged */
                instance->_error_callback(APP_XYZ_ERROR_NACK, instance->_error_arg);
            }

            if (isr_status & APP_XYZ_ERROR_TIMEOUT) 
			{ /* Timeout */
                instance->_error_callback(APP_XYZ_ERROR_TIMEOUT, instance->_error_arg);
            }
        }
	}
}