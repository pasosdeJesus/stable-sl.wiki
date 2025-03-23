

Test complete Webhook V1:
```
request.headers= Headers {                                                      
  'x-forwarded-for': '35.202.239.140', 
  'x-forwarded-proto': 'https',                                                                                                                                 
  host: 'stable-sl.pdj.app',                                                    
  connection: 'close',                                                                                                                                          
  'content-length': '561',                                                      
  accept: 'application/json, text/plain, */*',                                  
  'content-type': 'application/json',                                                                                                                           
  'user-agent': 'axios/1.7.9',                                                  
  'accept-encoding': 'gzip, compress, deflate, br',
  'x-forwarded-host': 'stable-sl.pdj.app',                                                                                                                      
  'x-forwarded-port': '3000'            
}
request.json()= {     
  data: {                               
    status: 'complete',                 
    orderId: '6475d8b5cbece07a5614dc53',
    phoneNumber: '234962469394',
    amount: 5.2,                        
    localCurrencyAmount: 4706,  
    localCurrencyIsoCode: 'NGN',
    countryIsoCode: 'NG',     
    provider: 'bank_transfer',
    network: 'SOLANA',                                                          
    address: '53L9ahwHcNnD4F11TqNHQgVUa75WgaCL2WGeiKiK2gCc',
    memo: '',       
    orderParams: '',                                                            
    carrierId: '67dd2a35ab899e32e7ac3758',                                      
    hash: 'WBwtQK4C49wa6hFYsKNnLDC3WbfH3mpQqWqAEQn6bdQjhvMsjQvXoqDh1qdMXtDDVcoHJvyKw4H9htubdDc3sgc',
    date: '2025-03-23T09:51:38.488Z'
  },
  hash: 'f65bb3025653d3b7fc3159b55ca9e6c83903d98e6904012d7b1f617e049a02cb'
}
```

Test complete Webhook V2:
```
request.headers= Headers {
  'x-forwarded-for': '35.202.239.140',
  'x-forwarded-proto': 'https',
  host: 'stable-sl.pdj.app',
  connection: 'close',
  'content-length': '487',
  accept: 'application/json, text/plain, */*',
  'content-type': 'application/json',
  'x-signature': '18ef8a194c712738e3ce13e9302c425b2726752d4dd2141fbe1f96711a088186',
  'user-agent': 'axios/1.7.9',
  'accept-encoding': 'gzip, compress, deflate, br',
  'x-forwarded-host': 'stable-sl.pdj.app',
  'x-forwarded-port': '3000'
}
request.json()= {                            
  data: {                                                                       
    status: 'complete',                                                         
    orderId: '6475d8b5cbece07a5614dc53',
    phoneNumber: '234962469394',        
    amount: 5.2,                        
    localCurrencyAmount: 4706,                                                  
    localCurrencyIsoCode: 'NGN',       
    countryIsoCode: 'NG',                                                                                                                                       
    provider: 'bank_transfer',                                                  
    network: 'SOLANA',                                                                                                                                          
    address: '53L9ahwHcNnD4F11TqNHQgVUa75WgaCL2WGeiKiK2gCc',                    
    memo: '',                                                                   
    orderParams: '',                                                                                                                                            
    carrierId: '67dd29f0ff7b3d070995e6ad',                                      
    hash: 'WBwtQK4C49wa6hFYsKNnLDC3WbfH3mpQqWqAEQn6bdQjhvMsjQvXoqDh1qdMXtDDVcoHJvyKw4H9htubdDc3sgc',
    date: '2025-03-23T09:55:53.914Z'                                                                                                                            
  }                                     
} 

```

I used Webhoooks V2, and used my development wallet in the sandbox.

Take note ot the Source Param by adding it in .env


We notice that the Sandbox Pay Widget supports two big methods of on-ramp:
1. Bank Trasnfer
2. Air Time

In our humble opinion Orage Money of Sierra Leone is more like a Bank Transfer.

