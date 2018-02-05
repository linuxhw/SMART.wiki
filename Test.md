About
=====

The structure of the reports directory is the following:

    {KIND OF DRIVE}/{VENDOR}/{MODEL}/{MD5 OF SERIAL}

    ( e.g. HDD/Seagate/ST9500423AS/888E6D826DA4 )

Based on SMART data we determine most reliable drive models and vendors by the
following formula:

    Rating = MAX( Power_On_Hours / ( 1 + Number_Of_Important_Errors ) ) / ( 365*24 )

    ( i.e. Rating = "Years before/between errors" )

Number_Of_Important_Errors — number of important errors that can indicate a drive failure:

    Current_Pending_Sector
    ECC_Uncorr_Error_Count
    End-to-End_Error
    Offline_Uncorrectable
    Reallocated_Event_Count
    Reallocated_Sector_Ct
    Reported_Uncorrect
    Soft_Read_Error_Rate
    Spin_Retry_Count
    Total_Pending_Sectors
    Unc_Soft_Read_Err_Rate