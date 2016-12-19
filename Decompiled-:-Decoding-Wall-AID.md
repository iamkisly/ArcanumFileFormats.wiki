```CPP
char aArtWallSSCC_ar[] = "art\\wall\\%s%s%c%c.art"; // idb

//----- (00457AB0) --------------------------------------------------------
int __cdecl sub_457AB0(int a1, int a2, int a3, int a4, char *a5)
//a5 - dest
{
  signed int v5; // eax@2

  if ( BYTE1(a3) & 4 )
  {
    v5 = 1;
  }
  else if ( a3 & 0x80 )
  {
    if ( a2 < 1 || a2 > 6 )
      v5 = 2;
    else
      v5 = 1;
  }
  else
  {
    v5 = 0;
  }
  sprintf(a5, aArtWallSSCC_ar, a1, off_578E80[a2], *((_BYTE *)off_578E7C[0] + v5), a4 + 48);
  return 1;
}
// 578E7C: using guessed type void **off_578E7C[5];
// 578E80: using guessed type void **off_578E80[4];
```
```CPP
void **off_578E7C[5] = { &off_578FEC, &off_578FE8, &off_578FE4, &off_578FE8, &off_578FE0 }; // weak
void **off_578E80[4] = { &off_578FE8, &off_578FE4, &off_578FE8, &off_578FE0 }; // weak
```