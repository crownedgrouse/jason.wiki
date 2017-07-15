# Pretty printing

## Kernighan and Ritchie's styles
### 'k&r'
```json
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            },
            {
               "value": "Open",
               "onclick": "OpenDoc()"
            },
            {
               "value": "Close", 
               "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```

### 'otbs'
```
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            },{
               "value": "Open",
               "onclick": "OpenDoc()"
            },{
               "value": "Close", 
               "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```
### 'stroustrup'
```
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            }
            ,{
               "value": "Open",
               "onclick": "OpenDoc()"
            }
            ,{
               "value": "Close", 
               "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```
## Allman style
'allman'
```
{
   "menu": 
   {
      "id": "file",
      "value": "File",
      "popup": 
      {
         "menuitem": 
         [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            },
            {
               "value": "Open",
               "onclick": "OpenDoc()"
            },
            {
               "value": "Close",
               "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```
## Whitesmiths' style
'whitesmiths'
```
{
"menu": 
   {
   "id": "file",
   "value": "File",
   "popup": 
      {
      "menuitem": 
         [
            {
            "value": "New",
            "onclick": "CreateNewDoc()"
            },
            {
            "value": "Open",
            "onclick": "OpenDoc()"
            },
            {
            "value": "Close",
            "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```
## GNU style
'gnu'
```
{
   "menu": 
      {
         "id": "file",
         "value": "File",
         "popup": 
            {
               "menuitem": 
                  [
                     {
                        "value": "New", 
                        "onclick": "CreateNewDoc()"
                     },
                     {
                        "value": "Open", 
                        "onclick": "OpenDoc()"
                     },
                     {
                        "value": "Close",
                        "onclick": "CloseDoc()"
                     }
                  ]
           }
     }
}
```
## Hortsmann style
'hortsmann'
```
{   "menu": 
    {   "id": "file",
        "value": "File",
        "popup": 
        {   "menuitem": 
            [
                {   "value": "New",
                    "onclick": "CreateNewDoc()"
                }
                ,
                {   "value": "Open",
                    "onclick": "OpenDoc()"
                }
                ,
                {   "value": "Close",
                    "onclick": "CloseDoc()"
                }
            ]
        }
    }
}
```

## Pico style
'pico'
```
{ "menu": 
  { "id": "file",
    "value": "File",
    "popup": 
       { "menuitem": 
         [ { "value": "New",
             "onclick": "CreateNewDoc()" },
           { "value": "Open",
             "onclick": "OpenDoc()" },
           { "value": "Close",
             "onclick": "CloseDoc()" } ] } } }
```

## Ratliff style
'ratliff'
```
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
               },
            {
               "value": "Open", 
               "onclick": "OpenDoc()"
               },
            {
               "value": "Close", 
               "onclick": "CloseDoc()"
               }
            ]
         }
      }
   }
```

## LISP style
'lisp'
```
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"},
            {
               "value": "Open", 
               "onclick": "OpenDoc()"},
            {
               "value": "Close",
               "onclick": "CloseDoc()"}]}}}
```