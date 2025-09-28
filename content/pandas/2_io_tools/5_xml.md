# XML: Parsing Legacy Team Sheets

Older scoring systems and some board exports ship XML. pandas reads them via `read_xml`.

```python
xml_data = """
<match>
  <players>
    <player name="Gill" role="opener" runs="72" />
    <player name="Rohit" role="opener" runs="41" />
  </players>
</match>
"""

players = pd.read_xml(xml_data, xpath=".//player")
players
```

Specify attributes or nested elements with XPath.

```python
players = pd.read_xml("feeds/team_sheet.xml", xpath="//team/player")
```

### Taming XML quirks
- XML often contains namespaces (`xmlns`). Use XPath with namespace dictionaries or strip them beforehand.
- Convert attribute types manually (`players["runs"] = players["runs"].astype(int)`).
- For deeply nested documents, consider `xml.etree.ElementTree` to customise parsing before handing data to pandas.
