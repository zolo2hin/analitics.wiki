### Пример успешного ответа		
1. Для одного объекта		
```		
{
    request: {
        query: {},
        body: {}
    },	
    data: {		
        id: 1,		
        caption: 'First item'		
    }		
}		
```		
		
2. Для списка объектов		
```		
{
    request: {
        query: {},
        body: {}
    },			
    data: [		
        {		
            id: 1,		
            caption: 'First item'		
        }, {		
            id: 2,		
            caption: 'Second item'		
        }		
    ]		
}		
```		
		
### Пример ошибки		
```		
{		
    errors: [		
        {		
            message: 'Invalid token'		
        }		
    ]		
}		
```