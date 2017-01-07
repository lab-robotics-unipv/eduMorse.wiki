
```const char *cJSON_GetErrorPtr(void)```

for analysing failed parses, this returns a pointer to the parse error  

```static int cJSON_strcasecmp(const char *s1, const char *s2)``` 

compare two strings  

```static char *cJSON_strdup(const char *str)``` 

duplicate a string  

```void cJSON_InitHooks(cJSON_Hooks *hooks)``` 

supply malloc, realloc and free functions to cJSON  

```static cJSON *cJSON_New_Item(void)``` 

internal constructor  

```void cJSON_Delete(cJSON *c)``` 

delete a cJSON structure  

```static const char *parse_number(cJSON *item, const char *num)``` 

parse the input text to generate a number and populate the result into item  

```static char *print_number(cJSON *item, printbuffer *p)``` 

render the number nicely from the given item into a string  

```static unsigned parse_hex4(const char *str)``` 

parse a string into a hexadecimal value  

```static const char *parse_string(cJSON *item, const char *str)``` 

parse the input text into an unescaped cstring and populate item  

 ```static char *print_str_ptr(const char *str, printbuffer *p)``` 

render the cstring provided to an unescaped version that can be printed  

```static char *print_string(cJSON *item, printbuffer *p)``` 

invoke print_str_ptr (which is useful) on an item  

```static const char *skip(const char *in)``` 

utility to jump whitespace and cr/lf  

```cJSON *cJSON_ParseWithOpts(const char *value, const char **return_parse_end, int require_null_terminated)``` 

parse an object, create a new root and populate  

```cJSON *cJSON_Parse(const char *value)``` 

default options for cJSON_Parse  

```char *cJSON_Print(cJSON *item)``` 

render a cJSON entity to text for transfer/storage  

```char *cJSON_PrintUnformatted(cJSON *item)``` 
render a cJSON entity to text for transfer/storag
e without any formatting  

```char *cJSON_PrintBuffered(cJSON *item, int prebuffer, int fmt)``` 

render a cJSON entity to text using a buffered strategy, prebuffer is a guess at the final size, guessing well reduces reallocation, fmt=0 gives unformatted, fmt=1 gives formatted  

```static const char *parse_value(cJSON *item, const char *value)``` 

parse core, when encountering text process appropriately  

```static char *print_value(cJSON *item, int depth, int fmt, printbuffer *p)``` 

render a value to text  

```static const char *parse_array(cJSON *item, const char *value)``` 

build an array from input text  

```static char print_array(cJSON *item, int depth, int fmt, printbuffer *p)``` 

render an array to text  

```static const char *parse_object(cJSON *item, const char *value)``` 

build an object from the text  

```static char print_object(cJSON *item, int depth, int fmt, printbuffer *p)``` 

render an object to text  

```int cJSON_GetArraySize(cJSON *array)``` 

get array size/array item/object item    

```cJSON cJSON_GetArrayItem(cJSON *array, int item)```  

```cJSON *cJSON_GetObjectItem(cJSON *object, const char *string)```  

```static void suffix_object(cJSON *prev, *cJSON item)``` 

utility for array list handling  

```static cJSON *create_reference(cJSON *item)``` 

utility for handling references  

```void cJSON_AddItemToArray(cJSON *array, cJSON *item)``` 

add item to array/object  

```void cJSON_AddItemToObject(cJSON *object, const char *string, cJSON *item)```  

```void cJSON_AddItemToObjectCS(cJSON *object, const char *string, cJSON *item)```  

```void cJSON_AddItemReferenceToArray(cJSON *array, cJSON *item)```  

```void cJSON_AddItemReferenceToObject(cJSON *object, const char *string, cJSON *item)```  

```cJSON *cJSON_DetachItemFromArray(cJSON *array, int which)``` 

detach/delete item from array/object  

```void cJSON_DeleteItemFromArraycJSON *array, int which)```  

```cJSON *cJSON_DetachItemFromObject(cJSON *object, const char *string)```  

```void cJSON_DeleteItemFromObject(cJSON *object, const char *string)```  

```void cJSON_InsertItemInArray(cJSON *array, int which, cJSON *newitem)``` 

replace array/object items with new ones  

```void cJSON_ReplaceItemInArray(cJSON *array, int which, cJSON *newitem)```  

```void cJSON_ReplaceItemInObject(cJSON *object, const char *string, cJSON *newitem)```  

```cJSON *cJSON_Duplicate(cJSON *item, int recurse)``` 

duplication  

```void *cJSON_Minify(char *json)``` 

remove unnecessary characters  