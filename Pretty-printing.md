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
```json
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
```json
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
```json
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
```json
{  "menu": 
   {  "id": "file",
      "value": "File",
      "popup": 
      {  "menuitem": 
         [  {  "value": "New",
               "onclick": "CreateNewDoc()"  },
            {  "value": "Open",
               "onclick": "OpenDoc()"  },
            {  "value": "Close",
               "onclick": "CloseDoc()"  }  ]  }  }  }
```

## Ratliff style
'ratliff'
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

## LISP style
'lisp'
```json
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

## GNU style (not available for now)
'gnu'
```json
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