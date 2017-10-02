**Welcome to the gdsparser wiki**!



this is a very basic parser for gds files written in DELPHI / PASCAL. 

main loop :


` > while mystreamposition < fs.size do`
`>     begin`
`>       RecordLength := GetRecordlength(fs, mystreamposition);`
`>       if RecordLength = 0 then`
`>       begin`
`>         Break;`
`>       end`
`>       else`
`>       begin`
`>         GDSToken := TGDSToken.Create;`
`>         try`
`>           GetTokenInfo(fs, mystreamposition, GDSToken.FID, GDSToken.FDataType);`
`>           RecordLength := RecordLength - 2;`
`>           ReadDataBytes(fs, GDSToken.FData, RecordLength, mystreamposition);`
`>           LINESTR := ' ';`
`>           for i := 0 to high(GDSToken.Data.BufferBytes) do`
`>           begin`
`>             LINESTR := LINESTR + ByteToHex(GDSToken.Data.BufferBytes[i]) + ' ';`
`>           end;`
`>           mmo_debug.Lines.Add('');`
`>           mmo_debug.Lines.Add('type ' + ByteToHex(GDSToken.ID));`
`>           mmo_debug.Lines.Add('name ' + GDSToken.Name);`
`>           mmo_debug.Lines.Add('len  ' + ByteToHex(RecordLength));`
`>           mmo_debug.Lines.Add('data type  ' + GDSToken.GDSDataType);`
`>           mmo_debug.Lines.Add('data ' + LINESTR);`
`>           ReadBuffer.clear;`
`>         finally`
`>           GDSToken.Free;`
`>         end;`
`>       end;`
`>     end;`
`>   `


