Welcome to the persistentStagingAreaGenerator wiki!

```powershell
Install-Module SqlServer -force;
#That gets us SMO. I forget the format, but something like:
$db = Get-SqlDatabase -ServerInstance '(localdb)\ProjectsV13' -Database 'myDbName';
#Figure out how to get primary key columns from a Table object.
$tableJson = $db.Tables | Select-Object Name, Schema, Urn, ExtendedProperties, Columns | ConvertTo-Json -Depth 3;

#Update
$tableJson = $tables | Select-Object Name, Schema, Urn, ExtendedProperties, @{n='Columns';e={$_.Columns | Select-Object Name, ExtendedProperties, DataType, ID, InPrimaryKey, Nullable, @{n='Length';e={$_.Properties['Length'].Value}}, @{n='NumericPrecision';e={$_.Properties['NumericPrecision'].Value}}, @{n='NumericScale';e={$_.Properties['NumericScale'].Value}} }}  | convertto-json -Depth 3;
#NOTE: That JSON does not reliably have collections that are easy to navigate. I think the thing I am doing with columns makes it worse.
#Maybe don't bother with that. Maybe write a SMO wrapper that emits JSON in just the way I'd like it? But start by assuming the un-fussed-with SMO ConvertTo-Json.

#Can use the Description properties in SSDT to add MS_Description properties to parts of tables as extended properties.
#Can also use its format to manually add others via scripts.
#These deploy correctly via SSDT publish actions.

#Notion: Take that $tableJson for a list of source tables and autocreate batch tables with Textrude.
#Schemas in DW-side Persistent Staging Area (PSA): F5_T1, F5_T2, Upsert_T1, Upsert_T2.
#Need to use F5 (full refresh) to get hard deletes (If you want to use CDC or Change Tracking, pay for BIMLFlex or some such)
#Upsert requires both Row Version and a Primary Key.
<#Then, write views against those tables for dims and facts.
Tag both Dims and Facts at table and column level with MS_Description that will become the description
fields in their Tabular Model incarnations.
If Possible, use the _T2 tables from the PSA so I can "update" the DW by blowing it away and
rebuilding it from PSA.
RE: Schema changes in source - If Source columns changes for PSA table, change name to prior and an incrementing num, create new,
union all together, default NULLs in non-aligned columns to 'Initialized On GETDATE()' or something.
Tag the dims with Extended Properties
that help document how they will be role played. The facts should conform to careful nomenclature
standards that allow for autocreation of foreign keys. Plan to use queries of FKs or Fact nomenclature
to autodetect relationships in Tabular Editor.
#>
<#Use SqlServer module again to dump out their metadata to JSON. Use Textrude to build dims, dim RPs,
and facts. Dump ALL the output into one folder for ease of picking it up in SSDT.
Build and deploy.
#>


#PONDERING: If I AM blowing away the Dims and rebuilding them from PSA, do I care if I nicely pull
#the dim RPs from the same SK? Or just make each its own dim and move on?
#I think if I treat PSA as upstream from my key-ing, but use the T2s to get the dims built correctly,
#then I do not need RPs, I can just build them separately.
#So, so, so. How do I build the PSA _T2s, and how do I join together T2 tables?
#There's got to be a good pattern. Or two?
#Maybe there's an INNER JOIN pattern that multiplies the key joined rows by range-aligned dates
#And a LEFT OUTER JOIN that gets the right-hand row by keys and when LEFT effective date is between
#RIGHT effective dates.

#Computationally un-cheap, but shrug. From a Disaster recovery perspective, I only care about my PSA, not the downstreams.
```


Beginning of my Textrude/Scriban templates for consuming the above JSON
```
{{
   func __SqlColumnFormatting_GetDataType(DataType, NumericPrecision, NumericScale, Length)
     case DataType
        when "int", "bit", "uniqueidentifier", "date", "datetime", "bigint", "smallint", "tinyint", "smalldatetime", "money", "smallmoney"
        "[" + DataType + "]";
        when "rowversion", "timestamp"
        "[varbinary](8)"
        when "text"
        "[varchar](max)"
        when "ntext"
        "[nvarchar](max)"
        when "image"
        "[varbinary](max)"
        when "numeric", "decimal"
        "[" + DataType + "](" + NumericScale + "," + NumericPrecision + ")";
        when "datetime2", "time", "datetimeoffset"
        "[" + DataType + "](" + NumericScale + ")";
        else
        "[" + DataType + "](" + Length + ")";
     end
   end

   func __SqlColumnFormatting_GetNull(Nullable)
     case Nullable
        when "false"
        "NOT NULL";
        when "true"
        "NULL"
     end
   end

   func __SqlColumnFormatting_GetLeadingComma(i)
     if i == 0
        " "
     else
        ","
     end
   end

# move function "SqlColumnFormatting" object....

textrude.create_library this "SqlColumnFormatting" ;
}}


{{for table in model1}}
{{i = 0;}}
CREATE TABLE [{{table.Schema}}].[{{table.Name}}]
(   {{for column in table.Columns.value}}
    {{
        SqlColumnFormatting.GetLeadingComma(i);
    }}[{{
        column.Name
    }}] {{
        SqlColumnFormatting.GetDataType(column.DataType, column.NumericPrecision, column.NumericScale, column.Length);
    }} {{
        SqlColumnFormatting.GetNull(column.Nullable);
    }}{{
        i = i + 1;
    }}{{end}}
)
{{end}}

```

