# Activate Python Virtual environment

    cd ~/insteonplm
    source bin/activate

# Start the interactive command line

    insteonplm_interactive --device /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A4016MLO-if00-port0 --workdir ~/insteonplm --verbose --logfile insteonplm.log

Replace `/dev/serial/...` with the Linux device name where your USB or Serial PLM is connected

	
Tail the log file from a separate terminal window to see results.  Almost nothing is printed to the terminal window, not even command acknowledgements.  

Terminal window 2

    tail -f ~/insteonplm/insteonplm.log
	
Terminal window 1

	insteonplm: connect
