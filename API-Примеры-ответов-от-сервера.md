### Пример успешного ответа		
1. Для одного объекта		
```		
{		
    data: {		
        id: 1,		
        caption: 'First item'		
    }		
}		
```		
		
2. Для группы объектов		
```		
{		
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