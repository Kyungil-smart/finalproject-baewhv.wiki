## 구글 시트를 tsv의 데이터로 받아와 프로젝트 내부에서 json형태로 변환 후 이를 파싱할 c#(RawData)클래스 및 Addressable 등록을 위한 시스템 입니다

- 시트의 url로 이루어진 `string`과 각 시트의 gid, 시트이름 의 형태로 이루어진 `Dictionary`를 가지고 있습니다 

### LoadAndConvert 의 역할 

1. url을 기준으로 시트의 고유id를 받아옵니다, 이후 string 형태로 addressable에 등록하기 위한 asset기준의 상대 경로와 os상의 절대경로를 만들어줍니다 
2. 이후 using문을 통해 시트다운을 시작해 다운종료 시점에 데이터 통신을 종료해줍니다 
3. 초기에 선언한 딕셔너리의 내부를 돌면서 `key`를 `gid`로 `value`를 `name`으로 다시 받아온 뒤 `"https://docs.google.com/spreadsheets/d/{sheetId}/export?format=tsv&gid={gid}"`를 통해 시트 다운로드를 시작합니다 
4. 이후 TsvToC로 c# 파일을 가공하고 TsvToJson으로 json 데이터 파일을 가공후 설정해둔 상대경로와 절대경로에 저장해 줍니다 

<details>
<summary> 전체 코드 </summary>

```csharp
    private void LoadAndConvert()
    {
        string sheetId = "";
        try
        {
            sheetId = _url.Split("d/")[1].Split('/')[0];
        }
        catch (Exception e)
        {
            EditorUtility.DisplayDialog("오류", "URL 주소 파싱 실패 : " + e.Message, "ok");
            return;
        }
        
        string addressAssetPath = "Assets/Data/Json";
        string assetPath = Path.Combine(Application.dataPath, "Data/Json");
        
        if (!Directory.Exists(assetPath)) Directory.CreateDirectory(assetPath);
        
        int loadSuccessCount = 0; 
        
        using (WebClient client = new WebClient())
        {
            foreach (var sheet in _gSheets)
            {
                string gid = sheet.Key;
                string sheetName = sheet.Value;
                string loadUrl = $"https://docs.google.com/spreadsheets/d/{sheetId}/export?format=tsv&gid={gid}";
                string addressSavePath = $"{addressAssetPath}/{sheetName}.json";
                string savePath = Path.Combine(assetPath, $"{sheetName}.json");
                
                try
                {
                    string tsvData = client.DownloadString(loadUrl);
                    
                    TsvToC(sheetName, tsvData);
                    
                    string jsonData = TsvToJson(tsvData);

                    File.WriteAllText(savePath, jsonData);

                    RegisterToAddressable(addressSavePath, sheetName);
                    
                    loadSuccessCount++;
                }
                catch (Exception e)
                {
                    EditorUtility.DisplayDialog("실패", e.Message, "ok");
                }
            }
        }
        AssetDatabase.Refresh();
        EditorUtility.DisplayDialog("완료", $"{loadSuccessCount}개의 데이터 어드레서블 등록", "ok");
    }
```
</details>

### `TsvToC`의 역할 

- 1번줄을 변수 이름으로 3번줄을 데이터 타입으로 시트에서 받아온 데이터를 변수로 만들어 가지고 있을 RawData와 이 데이터 리스트를 들고 있을 Table 클래스를 만들어 줍니다 

<details>
<summary> 전체 코드 </summary>

```csharp
    private void TsvToC(string sheetName, string tsvData)
    {
        #if UNITY_EDITOR
        string[] lines = tsvData.Split("\r\n");

        string[] names = lines[0].Split('\t');
        string[] types = lines[2].Split('\t');
        
        string cleanTableName = sheetName.ToLower().Replace("_table", "");
        string rawClassName = System.Globalization.CultureInfo.CurrentCulture.TextInfo.ToTitleCase(cleanTableName) + "RawData";
        string tableClassName = System.Globalization.CultureInfo.CurrentCulture.TextInfo.ToTitleCase(cleanTableName) + "Table";
        
        StringBuilder codeBuilder = new StringBuilder();
        
        codeBuilder.AppendLine("using System;");
        codeBuilder.AppendLine("using System.Collections.Generic;");
        codeBuilder.AppendLine();
        
        codeBuilder.AppendLine("// 자동으로 작성되는 코드입니다 데이터 코드 수정 시엔 여기가 아닌 sheet를 수정해 주세요 ");
        
        codeBuilder.AppendLine("[Serializable]");
        codeBuilder.AppendLine($"public class {rawClassName}");
        codeBuilder.AppendLine("{");

        for (int i = 0; i < names.Length; i++)
        {
            string varName = names[i].Trim();
            if (string.IsNullOrEmpty(varName)) continue;
            
            string varType = "string";
            if (i < types.Length && !string.IsNullOrEmpty(types[i].Trim()))
            {
                varType = types[i].Trim().ToLower();
            }
            
            if      (varType == "str")    varType = "string";
            else if (varType == "int")    varType = "int";
            else if (varType == "float")  varType = "float";
            else if (varType == "bool")   varType = "bool";
            else                          varType = "string";
            
            codeBuilder.AppendLine($"    public {varType} {varName};");
        }
        codeBuilder.AppendLine("}");
        codeBuilder.AppendLine();
        
        codeBuilder.AppendLine("[Serializable]");
        codeBuilder.AppendLine($"public class {tableClassName}");
        codeBuilder.AppendLine("{");
        codeBuilder.AppendLine($"    public List<{rawClassName}> data;"); 
        codeBuilder.AppendLine("}");
        
        string folderPath = Path.Combine(Application.dataPath, "Scripts/Data");
        
        if (!Directory.Exists(folderPath)) Directory.CreateDirectory(folderPath);
        
        string talbeFilePath = Path.Combine(folderPath, $"{tableClassName}.cs");
        File.WriteAllText(talbeFilePath, codeBuilder.ToString());
        #endif
    }
```
</details>

### `TsvToJson`의 역할 
- 1번줄을 key값으로 시트에서 들어온 데이터를 json의 형태로 만들어 줍니다 

<details>
<summary> 전체 코드 </summary>

```csharp
    private string TsvToJson(string tsvData)
    {
        string[] lines = tsvData.Split("\r\n");
        string[] headers = lines[0].Split('\t');
        
        StringBuilder jsonBuilder = new StringBuilder();
        jsonBuilder.Append("{\n  \"data\": [\n");

        for (int i = 3; i < lines.Length; i++)
        {
            string[] values = lines[i].Split('\t');
            jsonBuilder.Append("    {\n");

            for (int j = 0; j < headers.Length; j++)
            {
                if (j >= values.Length) break;
                
                string key = headers[j].Trim();
                string value = values[j].Trim();
                
                if (string.IsNullOrEmpty(key)) continue;
                
                bool isNum = int.TryParse(value, out _) || float.TryParse(value, out _);
                
                if (isNum) jsonBuilder.Append($"      \"{key}\": {value}");
                else       jsonBuilder.Append($"      \"{key}\": \"{value}\"");
                
                if (j < headers.Length - 1 && j < values.Length - 1) jsonBuilder.Append(",\n");
                else                                                 jsonBuilder.Append("\n");
            }
            jsonBuilder.Append("    }");
            
            if (i < lines.Length - 1) jsonBuilder.Append(",\n");
            else                      jsonBuilder.Append("\n");
        }
        jsonBuilder.Append("  ]\n}");
        return jsonBuilder.ToString();
    }
```

</details>

### `RegisterToAddressable`의 역할

- 유니티 `addressable`에 만들어진 `Json` 파일을 등록시켜 준 후 파일의 주소값을 시트의 이름 기준으로 지정해 줍니다 

<details>
<summary> 전체 코드 </summary>

```csharp
    private void RegisterToAddressable(string addressSavePath, string address)
    { 
        #if UNITY_EDITOR
        AddressableAssetSettings settings = AddressableAssetSettingsDefaultObject.Settings;
        if (settings == null) return;
        
        string guid = AssetDatabase.AssetPathToGUID(addressSavePath);

        AddressableAssetGroup sheetGroup = settings.DefaultGroup;
        AddressableAssetEntry entry = settings.CreateOrMoveEntry(guid, sheetGroup);
        
        entry.address = address;
        
        settings.SetDirty(AddressableAssetSettings.ModificationEvent.EntryMoved, entry, true);
        #endif
    }
```

</details>