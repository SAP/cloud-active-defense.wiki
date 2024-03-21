The following table summarizes all the options supported by the config files located under /configmanager/

Please refer to each individual sections for more details and for examples.

<table>
    <thead>
        <tr>
            <th colspan=5>Config path</th><th>Function</th><th>Values</th><th>Regex</th><th>Type</th><th>Overwrites value if not empty</th><th>Default value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>filters[{ }]</td><td>decoy</td><td>.key</td><td colspan=2></td><td rowspan=5>key+separator+value will be injected as specified in .inject or detected as specified in .detect if not overwritten by dynamic values (or string for injection)</td><td>any string</td><td>no</td><td>string</td><td>-</td><td>Mandatory</td>
        </tr>
        <tr>
            <td colspan=2></td><td>.dynamicKey</td><td colspan=2><td>valid regex string</td><td>yes</td><td>string</td><td>.key</td><td>Mandatory</td>
        </tr>
        <tr>
            <td colspan=2></td><td>.separator</td><td colspan=2></td><td>any string</td><td>no</td><td>string</td><td>-</td><td>=</td>
        </tr>
        <tr>
            <td colspan=2></td><td>.value</td><td colspan=2></td><td>any string</td><td>no</td><td>string</td><td>-</td><td>none</td>
        </tr>
        <tr>
            <td colspan=2></td><td>.dynamicValue</td><td colspan=2></td><td>valid regex string</td><td>yes</td><td>string</td><td>.value</td><td>none</td>
        </tr>
        <tr>
            <td colspan=2></td><td>string</td><td></td><td></td><td>Will be injected as is if set</td><td>any string</td><td>no</td><td>string</td><td>for injection: .(dynamic)key, .(dynamic)value, separator</td><td>none</td>
        </tr>
        <tr>
            <td colspan=11></td>
        </tr>
        <tr>
            <td></td><td>inject</td><td>.store</td><td>.inResponse</td><td></td><td>inject in the response to specified request</td><td rowspan=2>any endpoint (e.g. /login)</td><td>yes</td><td>string</td><td>-</td><td>none</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.inRequest</td><td></td><td>inject in specified request</td><td>yes</td><td>string</td><td>-</td><td>none</td>
        </tr>
        <tr>
          <td colspan=3></td><td>withVerb</td><td></td><td>http verbs considered for injection</td><td>"", GET, POST, UPDATE, DELETE, ...</td><td>no</td><td>string</td><td>-</td><td>all</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.as</td><td></td><td>in which part of the http traffic will be injected</td><td>cookie, header, body</td><td>no</td><td>string</td><td>-</td><td>Mandatory</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.at</td><td>.method</td><td>injection method to be used in combination with property;                     character, line inject at specified place; replace replaces first match of regex, always replaces all matches; before, after inject before/after match</td><td>character, line, replace, always, before, after</td><td>no</td><td>string</td><td>-</td><td>character: -0 (end of line)</td>
        </tr>
        <tr>
          <td colspan=4></td><td>.property</td><td>property for injection: regex string for replace, always, before, after; int for character, line</td><td>for int: 0 means at start, negative numbers are counted from the back; (e.g. lin: -4 is the 4th line from the end)</td><td>yes</td><td>string/int</td><td>-</td><td>Mandatory if .method is set</td>
        </tr>
        <tr><td colspan=11></td></tr>
        <tr>
          <td colspan=3></td><td>.whenTrue[{ }]</td><td>.key</td><td rowspan=3>if key=value existsin .in; then inject; else don't</td><td>valid regex string</td><td>yes</td><td>string</td><td>-</td><td>Mandatory if .whenTrue is set</td>
        </tr>
        <tr>
          <td colspan=4></td><td class="text-left">.value</td><td>valid regex string</td><td>yes</td><td>string</td><td>-</td><td>Mandatory if .key is set</td>
        </tr>
        <tr>
          <td colspan=4></td><td class="text-left">.in</td><td>cookie, header, url, getParam, postParam, payload</td><td>no</td><td>string</td><td>-</td><td>Mandatory if key is set</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.whenFalse[{ }]</td><td>.key</td><td rowspan=3>if key=value exists in .in; then do not inject; else inject</td><td>valide regex string</td><td>yes</td><td>string</td><td>-</td><td>Mandatory .whenFalse is set</td>
        </tr>
        <tr>
          <td colspan=4></td><td class="text-left">.value</td><td>valide regex string</td><td>yes</td><td>string</td><td>-</td><td>Mandatory if .key is set</td>
        </tr>
        <tr>
          <td colspan=4></td><td class="text-left">.in</td><td>cookie, header, url, getParam, postParam, payload</td><td>no</td><td>string</td><td>-</td><td>Mandatory if .key is set</td>
        </tr>
        <tr><td colspan=11></td></tr>
        <tr>
          <td></td><td>detect</td><td>.seek</td><td>.inRequest</td><td></td><td>detect in request</td><td rowspan=2>any endpoint(e.g. /login)</td><td>yes</td><td>string</td><td>-</td><td>none</td>
        </tr>
        <tr>
          <td colspan=3></td><td>inResponse</td><td></td><td>detect in response</td><td>yes</td><td>string</td><td>-</td><td>none</td>
        </tr>
        <tr>
          <td colspan=3></td><td>withVerb</td><td></td><td>detect for verb</td><td>GET, POST, UPDATE, DELETE, ...</td><td>no</td><td>string</td><td>-</td><td>all</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.in</td><td></td><td>in which part of the http traffic will be detected</td><td>cookie, header, url, getParam, postParam, payload</td><td>no</td><td>string</td><td>-</td><td>Mandatory</td>
        </tr>
        <tr><td colspan=11></td></tr>
        <tr>
          <td colspan=2></td><td>.alert</td><td>.severity</td><td></td><td>which severity should the alarm send have</td><td>LOW, MEDIUM, HIGH</td><td>no</td><td>string</td><td>-</td><td>Mandatory</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.whenSeen</td><td></td><td>alert if the key is seen (found in specified request/response)</td><td>true, false</td><td>no</td><td>bool</td><td>-</td><td>false</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.whenComplete</td><td></td><td>alert if key=value is found</td><td>true, false</td><td>no</td><td>bool</td><td>-</td><td>false</td>
        </tr>
        <tr>
          <td colspan=3></td><td>whenModified</td><td></td><td>alert if key=(not value) is found</td><td>true, false</td><td>no</td><td>bool</td><td>-</td><td>false</td>
        </tr>
        <tr>
          <td colspan=3></td><td>.whenAbsent</td><td></td><td>alert if key is not seen</td><td>true, false</td><td>no</td><td>bool</td><td>-</td><td>false</td>
        </tr>
    </tbody>
</table>
