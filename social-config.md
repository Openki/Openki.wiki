<code>

    ServiceConfiguration.configurations.remove({
    	service: 'facebook'
    });
    ServiceConfiguration.configurations.insert({
    	service: 'facebook',
    	loginStyle: "popup", 
    	appId: '000000000000000',
    	secret: 'ffffffffffffffffffffffffffffffff'
    });
    
    ServiceConfiguration.configurations.remove({
    	service: "github"
    });
    ServiceConfiguration.configurations.insert({
    	service: "github", 
    	loginStyle: "popup", 
    	clientId: "ffffffffffffffffffff", 
    	secret: "ffffffffffffffffffffffffffffffffffffffff"
    });
    
</code>