# String data types:

<table>
  <tbody>
    <tr>
      <th style="width:20%">Data type</th>
      <th>Description</th>
      <th>Max char length</th>
      <th>Storage</th>
    </tr>
    <tr>
      <td>char(n)</td>
      <td>Fixed-length non-Unicode character data (n must be between 1 and 8000)</td>
      <td>8,000</td>
      <td>n bytes (uses one byte for each character)</td>
    </tr>
    <tr>
      <td>varchar(n)</td>
      <td>Variable-length non-Unicode character data (n must be between 1 and 8000)</td>
      <td>8,000</td>
      <td>n bytes + 2 bytes</td>
    </tr>
    <tr>
      <td>varchar(max)</td>
      <td>Variable-length non-Unicode character data</td>
      <td>&nbsp;</td>
      <td>up to 2 GB</td>
    </tr>
    <tr>
      <td>nchar(n)</td>
      <td>Fixed-length Unicode character data (n must be between 1 and 4000)</td>
      <td>4,000</td>
      <td>&nbsp;2 * n bytes (uses two bytes for each character)</td>
    </tr>
    <tr>
      <td>nvarchar(n)</td>
      <td>Variable-length Unicode character data (n must be between 1 and 4000)</td>
      <td>4,000</td>
      <td>2 * n bytes + 2 bytes (uses two bytes for each character)</td>
    </tr>
    <tr>
      <td>nvarchar(max)</td>
      <td>Variable-length Unicode character data</td>
      <td>&nbsp;</td>
      <td>up to 2 GB</td>
    </tr>
    <tr>
      <td>binary(n)</td>
      <td>Fixed-length binary data (n must be between 1 and 8000)</td>
      <td>8,000</td>
      <td>n bytes</td>
    </tr>
    <tr>
      <td>varbinary(n)</td>
      <td>Variable-length binary data (n must be between 1 and 8000)</td>
      <td>8,000</td>
      <td>actual length of data entered + 2 bytes</td>
    </tr>
    <tr>
      <td>varbinary(max)</td>
      <td>Variable-length binary data</td>
      <td>2GB</td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>

***
***

# Numeric data types:

<table>
  <tbody>
    <tr>
      <th style="width:20%">Data type</th>
      <th>Description</th>
      <th style="width:10%">Storage</th>
    </tr>
    <tr>
      <td>bit</td>
      <td>Integer that can be 0, 1, or NULL</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>tinyint</td>
      <td>Allows whole numbers from 0 to 255</td>
      <td>1 byte</td>
    </tr>
    <tr>
      <td>smallint</td>
      <td>Allows whole numbers between -32,768 and 32,767</td>
      <td>2 bytes</td>
    </tr>
    <tr>
      <td>int</td>
      <td>Allows whole numbers between -2,147,483,648 and 2,147,483,647 </td>
      <td>4 bytes</td>
    </tr>
    <tr>
      <td>bigint</td>
      <td>Allows whole numbers between -9,223,372,036,854,775,808 and 9,223,372,036,854,775,807 </td>
      <td>8 bytes</td>
    </tr>
    <tr>
      <td>decimal(p,s)</td>
      <td>
        Fixed precision and scale numbers.
        <p>Allows numbers from -10^38 +1 to 10^38 –1.</p>
        <p>The p parameter indicates the maximum total number of digits that can  be stored (both to the left and to the right of the decimal point). p  must be a value from 1 to 38. Default is 18.</p>
        <p>The s parameter indicates the maximum number of digits stored to the  right of the decimal point. s must be a value from 0 to p. Default value  is 0</p>
      </td>
      <td>5-17 bytes</td>
    </tr>
    <tr>
      <td>numeric(p,s)</td>
      <td>
        Fixed precision and scale numbers.
        <p>Allows numbers from -10^38 +1 to 10^38 –1.</p>
        <p>The p parameter indicates the maximum total number of digits that can  be stored (both to the left and to the right of the decimal point). p  must be a value from 1 to 38. Default is 18.</p>
        <p>The s parameter indicates the maximum number of digits stored to the right of the decimal points must be a value from 0 to p. Default value  is 0</p>
      </td>
      <td>5-17 bytes</td>
    </tr>
    <tr>
      <td>smallmoney</td>
      <td>Monetary data from -214,748.3648 to 214,748.3647</td>
      <td>4 bytes</td>
    </tr>
    <tr>
      <td>money</td>
      <td>Monetary data from -922,337,203,685,477.5808 to 922,337,203,685,477.5807</td>
      <td>8 bytes</td>
    </tr>
    <tr>
      <td>float(n)</td>
      <td>
        Floating precision number data from -1.79E + 308 to 1.79E + 308.
        <p> The n parameter indicates whether the field should hold 4 or 8 bytes. float(24) holds a 4-byte field and float(53) holds an 8-byte field. Default value of n is 53. </p>
      </td>
      <td>4 or 8 bytes</td>
    </tr>
    <tr>
      <td>real</td>
      <td>Floating precision number data from -3.40E + 38 to 3.40E + 38</td>
      <td>4 bytes</td>
    </tr>
  </tbody>
</table>

***
***

# Date and time data types:

<table>
  <tbody>
    <tr>
      <th style="width:20%">Data type</th>
      <th>Description</th>
      <th style="width:10%">Storage</th>
    </tr>
    <tr>
      <td>datetime</td>
      <td>From January 1, 1753 to December 31, 9999 with an accuracy of 3.33 milliseconds</td>
      <td>8 bytes</td>
    </tr>
    <tr>
      <td>datetime2</td>
      <td>From January 1, 0001 to December 31, 9999 with an accuracy of 100 nanoseconds</td>
      <td>6-8 bytes</td>
    </tr>
    <tr>
      <td>smalldatetime</td>
      <td>From January 1, 1900 to June 6, 2079 with an accuracy of 1 minute</td>
      <td>4 bytes</td>
    </tr>
    <tr>
      <td>date</td>
      <td>Store a date only. From January 1, 0001 to December 31, 9999</td>
      <td>3 bytes</td>
    </tr>
    <tr>
      <td>time</td>
      <td>Store a time only to an accuracy of 100 nanoseconds</td>
      <td>3-5 bytes</td>
    </tr>
    <tr>
      <td>datetimeoffset</td>
      <td>The same as datetime2 with the addition of a time zone offset</td>
      <td>8-10 bytes</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>
        Stores a unique number that gets updated every time a row gets created or modified. The timestamp value is based upon an internal clock and does not correspond to real time. Each table may have only one timestamp variable.
      </td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>