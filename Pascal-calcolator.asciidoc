 Uses CRT;
    Var
        a,b:Real;
        otw:Real;
        v:Char;
 Begin
  ClrScr;
          Write('Perwoe chislo: ');ReadLN(a);
          Write('Logiceskay operaciy: ');Readln(v);
          Write('Wtoroe chislo: ');
          ReadLN(b);
     Case v of
               '+':begin otw:=a+b end;
               '-':begin otw:=a-b end;
               
                  else
                      WriteLn('Ochibka wwoda operacii!');
                  end;
   WriteLN;
   WriteLN('Otwet: ',otw:5:3);
  ReadKey;
End.