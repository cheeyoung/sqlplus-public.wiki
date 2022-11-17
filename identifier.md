### 
[72 ORA-00900 to ORA-01499](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-00900.html#GUID-D9EBDFFA-88C6-4185-BD2C-E1B959A97274)
> <b>ORA-00904: <i>string</i>: invalid identifier</b>  
> <b>Cause:</b> The identifier or column name entered was invalid.  
> <b>Action:</b> Enter a valid identifier or column name. A valid identifier must begin with a letter, be less than or equal to 128 characters, and consist of only alphanumeric characters and the special characters $, _, and #. If it contains other characters, then it must be enclosed in double quotation marks. It must not be a reserved word, unless it is enclosed in double quotation marks. If double quotation marks and mixed case were used for a column name when creating the table, then references to that column must use matching case and quotation marks.
  
[73 ORA-01500 to ORA-02098](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-01500.html#GUID-65B2B9E5-7075-4D53-91B8-FCAECA0AEE0E)
> <b>ORA-01740: missing double quote in identifier</b>  
> ...  
> <b>ORA-01741: illegal zero-length identifier</b>  
> <b>Cause:</b> An attempt was made to use two double quotes ("") as an identifier. An identifier must be at least one character long.  
> <b>Action:</b> insert at least one character between the double quotes in the identifier. If a blank identifier is required, specify a blank space between the double quotes (" ").