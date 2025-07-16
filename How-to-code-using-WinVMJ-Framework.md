# How to code 
This section will explain on how to code using WinVMJ Framework to create core and delta modules. There will be two case studies that are being used for example, which are the Bank Account and Payment Gateway case study.

## Bank Account
To demonstrate how to implement the core and delta modules using WinVMJ Framework, we will use the Bank Account case study as the example. There is only one core module in the Bank Account case study, which is the account and the delta module used for the example is dailylimit.

### Bank Account Core: Account
This picture shows the structure of the account core module
<img width="392" height="389" alt="image" src="https://github.com/user-attachments/assets/dacff261-a4e4-4639-96f9-9a2444401e54" />

#### `module-info.java`

`module-info.java` is used to define module dependencies in a Java modular application. For example, if the delta module requires implementations provided by the core module, this dependency must be explicitly declared within the module-info.java file of the delta module. 
```
module accountpl.account.core {
	exports accountpl.account;
    exports accountpl.account.core;
	requires vmj.routing.route;
	requires vmj.hibernate.integrator;
	requires prices.auth.vmj;
	requires java.logging;
	requires java.naming;

	opens accountpl.account.core to org.hibernate.orm.core, gson;
}
```
In this `module-info.java`, you can see that it requires only the VMJ Library and not to any other modules since this is a core module and not a delta module.

#### accountpl.account package
The accountpl.account package contains the `model` and `resource` that will be more explained later. But, accountpl.account package also contains two important files, which are the `AccountFactory.java` and `AccountResourceFactory.java`. These two files are the **Factory Pattern** that are responsible in managing object creation and ensures the correct combination of core and delta components is instantiated based on the selected configuration, including the proper ordering of multiple delta modules when needed.

`AccountFactory.java` is used to create instances of the main module, which in this case is the Account. AccountFactory can be used in core or delta module
```
package accountpl.account;

import accountpl.account.core.Account;
import java.lang.reflect.Constructor;
import java.util.logging.Logger;



public class AccountFactory{
    private static final Logger LOGGER = Logger.getLogger(AccountFactory.class.getName());

    public AccountFactory()
    {

    }

    
    public static Account createAccount(String fullyQualifiedName, Object ... base)
    {
        Account record = null;
        if(true)
        {
            try {
                Class<?> clz = Class.forName(fullyQualifiedName);
                Constructor<?>[] constructorList = clz.getDeclaredConstructors();
                Constructor<?> constructor = null;
                for (int i = 0; i < constructorList.length; i++) {
                    try {
                        constructor = constructorList[i];
                        System.out.println(constructor.toString());
                        record = (Account) constructor.newInstance(base);
                        i = constructorList.length;
                    } catch (IllegalArgumentException e) {
                        if (i < constructorList.length - 1) {
                            System.out.println("Trying other constructor");
                            continue;
                        } else {
                            throw e;
                        }
                    }
                }
            }
        catch (IllegalArgumentException e)
        {
            LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to run: Check your constructor argument");
            System.exit(20);
        }
        catch (ClassCastException e)
        {   LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to cast the object");
            System.exit(30);
        }
        catch (ClassNotFoundException e)
        {
            LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Decorator can't be applied to the object");
            System.exit(40);
        }
        catch (Exception e)
        {
            LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            System.exit(50);
        }
        }
        else
        {
            System.out.println("Config Fail");
            System.exit(10);
        }
        return record;
    }

}

```

`AccountResourceFactory.java` is used to create the resource layer, which will responsible to handle communication between the interface and service layer.
```
package accountpl.account;

import accountpl.account.core.AccountResource;
import java.lang.reflect.Constructor;
import java.util.logging.Logger;



public class AccountResourceFactory{
    private static final Logger LOGGER = Logger.getLogger(AccountFactory.class.getName());

    public AccountResourceFactory()
    {

    }

    public static AccountResource createAccountResource(String fullyQualifiedName, Object ... base)
    {
        AccountResource record = null;
        if(true)
        {
        try {
            Class<?> clz = Class.forName(fullyQualifiedName);
            Constructor<?> constructor = clz.getDeclaredConstructors()[0];
            System.out.println(constructor.toString());
            record = (AccountResource) constructor.newInstance(base);
        } 
        catch (IllegalArgumentException e)
        {
            LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to run: Check your constructor argument");
            System.exit(20);
        }
        catch (ClassCastException e)
        {   LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to cast the object");
            System.exit(30);
        }
        catch (ClassNotFoundException e)
        {
            LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Decorator can't be applied to the object");
            System.exit(40);
        }
        catch (Exception e)
        {
            LOGGER.severe("Failed to create instance of Account.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            System.exit(50);
        }
        }
        else
        {
            System.out.println("Config Fail");
            System.exit(10);
        }
        return record;
    }

}

```

#### model package
The model package contains all classes related to the Account model itself, including interface and entity.
- `Account.java` serves as an interface for the Account model, defining all the methods that must be implemented by any instance of Account.
```
public interface Account {
	public boolean update(int x);
	public int getBalance();
	public void setBalance(int balance);
	HashMap<String, Object> toHashMap();
}
```
- `AccountComponent.java` implements the Account interface and provides concrete implementations for abstract methods that have consistent behavior across all types of Account. For methods whose implementations vary depending on the specific account type, the corresponding abstract methods can be left unimplemented. Additionally, AccountComponent serves as a base entity that includes the core attributes shared by all Account classes.
```
@Entity
@Table(name="account_comp")
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class AccountComponent implements Account{
	
	@Id
	protected int id_account; 
	protected int balance;
	protected String objectName = AccountImpl.class.getName();

	public int getId_account() {
		return this.id_account;
	}

	public void setId_account(int id_account) {
		this.id_account = id_account;
	}
	

	public int getBalance() {
		return this.balance;
	}

	public void setBalance(int balance) {
		this.balance = balance;
	}

	public abstract boolean update(int x);

	@Override
    public String toString() {
        return "{" +
            " id_account='" + getId_account() + "'" +
            ", balance='" + getBalance() + "'" +
            "}";
    }

    public HashMap<String, Object> toHashMap() {
        HashMap<String, Object> accountMap = new HashMap<String,Object>();
        accountMap.put("id_account", getId_account());
        accountMap.put("balance", getBalance());
        return accountMap;
    }
}
```
- `AccountDecorator.java` extends the `AccountComponent.java` to implement the Decorator pattern, enabling subclasses to enhance or override the behavior of the base component while preserving its original functionality.
```
@MappedSuperclass
public abstract class AccountDecorator extends AccountComponent{
	
    @OneToOne(cascade=CascadeType.ALL)
	protected AccountComponent record;
		
	public AccountDecorator (AccountComponent record, String objectName) {
		this.record = record;
        Random r = new Random();
		this.id_account = Math.abs(r.nextInt());
		this.record.objectName = objectName;
	}

	public AccountDecorator(int id_account, AccountComponent record) {
        this.id_account= id_account;
        this.record = record;
    }

    public AccountDecorator() {
        super();
        this.record = new AccountImpl();
        Random r = new Random();
		this.id_account = Math.abs(r.nextInt());
    }

	public int getBalance() {
		return this.record.getBalance();
	}
	public void setBalance(int balance) {
		this.record.setBalance(balance);
	}
	
	public int getId_account() {
		return this.record.getId_account();
	}
	public void setId_account(int id_account) {
		this.record.setId_account(id_account);
	}

    public AccountComponent getRecord() {
        return this.record;
    }

    public void setRecord(AccountComponent record) {
        this.record = record;
    }
    
	public boolean update(int x) {
		return record.update(x);
	}

	public HashMap<String, Object> toHashMap() {
        return this.record.toHashMap();
    }
}
```
- `AccountImpl.java` is responsible to provide concrete implementation and is used in the core module to represent the Account record.
```
@Entity(name="account_impl")
@Table(name="account_impl")
public class AccountImpl extends AccountComponent {


	public AccountImpl(int balance, int id_account) {
		this.balance = balance;
		this.id_account = id_account;
		this.objectName = AccountImpl.class.getName();
	}
	
	public AccountImpl(int balance) {
		Random r = new Random();
		this.id_account = Math.abs(r.nextInt());
		this.balance = balance;
		this.objectName = AccountImpl.class.getName();
	}

	public AccountImpl()
	{
		Random r = new Random();
		this.id_account = Math.abs(r.nextInt());
        this.balance = 0;
        this.objectName = AccountImpl.class.getName();
	}


	public boolean update(int x) {
		int newBalance = balance + x;
		if (newBalance < 0)
			return false;
		balance = newBalance;
		return true;
	}

}
```

#### resource package
The resource package contains all classes related to the business logic of Account as well as the routing for endpoints accessible when the application is running.
- `AccountResource.java` serves as an interface defining the business logic that must be implemented by any Account component.
```
public interface AccountResource {
    List<HashMap<String,Object>> saveAccount(VMJExchange vmjExchange);
    HashMap<String, Object> updateAccount(VMJExchange vmjExchange);
    HashMap<String, Object> getAccount(VMJExchange vmjExchange);
    List<HashMap<String,Object>> getAllAccount(VMJExchange vmjExchange);
    List<HashMap<String,Object>> deleteAccount(VMJExchange vmjExchange);
}
```

- `AccountResourceComponent.java` implements the AccountResource interface and serves as an abstract base to be implemented on the implementation.
```
public abstract class AccountResourceComponent implements AccountResource{
	protected RepositoryUtil<Account> accountRepository;

    public AccountResourceComponent(){
        this.accountRepository = new
        		RepositoryUtil<Account>(accountpl.account.core.AccountComponent.class);
    }

    public abstract List<HashMap<String,Object>> saveAccount(VMJExchange vmjExchange);
    public abstract Account createAccount(VMJExchange vmjExchange);
    public abstract Account createAccount(VMJExchange vmjExchange, int id);
    public abstract HashMap<String, Object> updateAccount(VMJExchange vmjExchange);
    public abstract HashMap<String, Object> getAccount(VMJExchange vmjExchange);
    public abstract List<HashMap<String,Object>> getAllAccount(VMJExchange vmjExchange);
    public abstract List<HashMap<String,Object>> transformAccountListToHashMap(List<Account> AccountList);
    public abstract List<HashMap<String,Object>> deleteAccount(VMJExchange vmjExchange);
    public abstract HashMap<String,Object> updateBalance(VMJExchange vmjExchange);
}
``` 

- `AccountResourceDecorator.java` extends the `AccountResourceComponent.java` to implement the Decorator pattern.
```
public abstract class AccountResourceDecorator extends AccountResourceComponent{
	
	protected AccountResourceComponent record;

    public AccountResourceDecorator(AccountResourceComponent record) {
        this.record = record;
    }

    public List<HashMap<String,Object>> saveAccount(VMJExchange vmjExchange){
		return record.saveAccount(vmjExchange);
	}

    public Account createAccount(VMJExchange vmjExchange){
		return record.createAccount(vmjExchange);
	}

	public Account createAccount(VMJExchange vmjExchange, int id){
		return record.createAccount(vmjExchange, id);
	}

    public HashMap<String, Object> updateAccount(VMJExchange vmjExchange){
		return record.updateAccount(vmjExchange);
	}

    public HashMap<String, Object> getAccount(VMJExchange vmjExchange){
		return record.getAccount(vmjExchange);
	}

    public List<HashMap<String,Object>> getAllAccount(VMJExchange vmjExchange){
		return record.getAllAccount(vmjExchange);
	}

    public List<HashMap<String,Object>> transformAccountListToHashMap(List<Account> accountList){
		return record.transformAccountListToHashMap(accountList);
	}

    public List<HashMap<String,Object>> deleteAccount(VMJExchange vmjExchange){
		return record.deleteAccount(vmjExchange);
	}
    
    public HashMap<String, Object> updateBalance(VMJExchange vmjExchange){
		return record.updateAccount(vmjExchange);
	}
}
```

- `AccountResourceImpl.java` is responsible to provide concrete implementation of business logic and also the routing for each method, which is represented by using the @Route annotation.
```
public class AccountResourceImpl extends AccountResourceComponent{

	// @Restriced(permission = "")
    @Route(url="call/account/save")
    public List<HashMap<String,Object>> saveAccount(VMJExchange vmjExchange){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		Account account = createAccount(vmjExchange);
		accountRepository.saveObject(account);
		return getAllAccount(vmjExchange);
	}

    public Account createAccount(VMJExchange vmjExchange){
		String balanceStr = (String) vmjExchange.getRequestBodyForm("balance");
		int balance = Integer.parseInt(balanceStr);

		String idStr = (String) vmjExchange.getRequestBodyForm("id_account");
		int id_account = Integer.parseInt(idStr);

		
		Account account = AccountFactory.createAccount("accountpl.account.core.AccountImpl", balance, id_account);
			return account;
	}

	public Account createAccount(VMJExchange vmjExchange, int id){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		String balanceStr = (String) vmjExchange.getRequestBodyForm("balance");
		int balance = Integer.parseInt(balanceStr);
		
		Account account = AccountFactory.createAccount("accountpl.account.core.AccountImpl", balance);
			return account;
	}


    // @Restriced(permission = "")
    @Route(url="call/account/update")
    public HashMap<String, Object> updateAccount(VMJExchange vmjExchange){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		String idStr = (String) vmjExchange.getRequestBodyForm("id_account");
		int id = Integer.parseInt(idStr);
		Account account = accountRepository.getObject(id);

		String balanceStr = (String) vmjExchange.getRequestBodyForm("balance");
		account.setBalance(Integer.parseInt(balanceStr));

		accountRepository.updateObject(account);

		account = accountRepository.getObject(id);
        return account.toHashMap();
		
	}

	// @Restriced(permission = "")
    @Route(url="call/account/detail")
    public HashMap<String, Object> getAccount(VMJExchange vmjExchange){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		String idStr = vmjExchange.getGETParam("id_account"); 
		int id = Integer.parseInt(idStr);
		Account account = accountRepository.getObject(id);
		return account.toHashMap();
	}

	// @Restriced(permission = "")
    @Route(url="call/account/list")
    public List<HashMap<String,Object>> getAllAccount(VMJExchange vmjExchange){
		List<Account> accountList = accountRepository.getAllObject("account_impl", AccountImpl.class.getName());
		System.out.println(accountList);
		return transformAccountListToHashMap(accountList);
	}

    public List<HashMap<String,Object>> transformAccountListToHashMap(List<Account> accountList){
		List<HashMap<String,Object>> resultList = new ArrayList<HashMap<String,Object>>();
        for(int i = 0; i < accountList.size(); i++) {
            resultList.add(accountList.get(i).toHashMap());
        }

        return resultList;
	}

	// @Restriced(permission = "")
    @Route(url="call/account/delete")
    public List<HashMap<String,Object>> deleteAccount(VMJExchange vmjExchange){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		String idStr = (String) vmjExchange.getRequestBodyForm("id_account");
		int id = Integer.parseInt(idStr);
		accountRepository.deleteObject(id);
		return getAllAccount(vmjExchange);
	}

    @Route(url="call/account/balanceupdate")
	public HashMap<String,Object> updateBalance(VMJExchange vmjExchange) {
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		String idStr = (String) vmjExchange.getRequestBodyForm("id_account");
		int id = Integer.parseInt(idStr);
		Account account = accountRepository.getObject(id);
		int nowbalance = account.getBalance();

		String amountStr = (String) vmjExchange.getRequestBodyForm("amount");
		int amount = Integer.parseInt(amountStr);
		
		int total = nowbalance + amount;
		if (total < 0)
			System.out.println("Transaction Failed");
		else {
			System.out.println("Transaction Success");
			account.setBalance(total);
		}

		accountRepository.updateObject(account);
		account = accountRepository.getObject(id);
        return account.toHashMap();
	}

}
```

### Bank Account Delta: Dailylimit
This picture shows the structure of the dailylimit module, which is a delta module
<img width="369" height="205" alt="image" src="https://github.com/user-attachments/assets/09cb98bf-4185-4987-a9f8-963df0b98fc1" />

#### `module-info.java`
Similar to the `module-info.java` in the core module, `module-info.java` in the delta module is used to define module dependencies, including the corresponding core module. Since the core module for dailylimit is the accountpl.account.core, it needs to be declared within the `module-info.java` for the delta.
```
module accountpl.account.dailylimit {
	requires accountpl.account.core;
    exports accountpl.account.dailylimit;

	requires vmj.routing.route;
	requires vmj.hibernate.integrator;
	requires prices.auth.vmj;
	requires java.logging;
	requires java.naming;

	opens accountpl.account.dailylimit to org.hibernate.orm.core, gson;
}
```

#### model package
The model package contains the model implementation of the dailylimit delta module. This module enhances and modifies the core functionality of the existing AccountComponent by utilizing the Decorator Pattern. As a result, the dailylimit delta model extends from AccountDecorator, allowing it to wrap and extend the behavior of the underlying AccountComponent dynamically.
```
@Entity(name="account_dailylimit")
@Table(name="account_dailylimit")
public class AccountImpl extends AccountDecorator {

	protected int dailyLimit;
	protected int withdraw;
	public AccountImpl() {
		super();
	}

	public int getDailyLimit() {
		return this.dailyLimit;
	}

	public void setDailyLimit(int dailyLimit) {
		this.dailyLimit = dailyLimit;
	}
	public int getWithdraw() {
		return this.withdraw;
	}

	public void setWithdraw(int withdraw) {
		this.withdraw = withdraw;
	}
}
```

#### resource package
The resource package contains the business logic implementation and the routing for the methods of the dailylimit delta module. This module enhances and modifies the core functionality of the existing AccountResourceComponent by utilizing the Decorator Pattern. As a result, the dailylimit delta model extends from AccountResourceDecorator, allowing it to wrap and extend the behavior of the underlying AccountResourceComponent dynamically.
```
public class AccountResourceImpl extends AccountResourceDecorator {
    public AccountResourceImpl (AccountResourceComponent record) {
    	super(record);
    }

    // @Restriced(permission = "")
    @Route(url="call/dailylimit/save")
    public List<HashMap<String,Object>> save(VMJExchange vmjExchange){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		Account account = create(vmjExchange);
		accountRepository.saveObject(account);
		return getAll(vmjExchange);
	}

    public Account create(VMJExchange vmjExchange){
		int dailyLimit = (int) vmjExchange.getRequestBodyForm("dailyLimit");
		int withdraw = (int) vmjExchange.getRequestBodyForm("withdraw");
		Account account = record.createAccount(vmjExchange);
		Account deco = AccountFactory.createAccount("accountpl.dailylimit.core.AccountImpl", account, dailyLimit, withdraw);
		return deco;
	}

	// @Restriced(permission = "")
    @Route(url="call/dailylimit/detail")
    public HashMap<String, Object> get(VMJExchange vmjExchange){
		return record.getAccount(vmjExchange);
	}

	// @Restriced(permission = "")
    @Route(url="call/dailylimit/list")
    public List<HashMap<String,Object>> getAll(VMJExchange vmjExchange){
    	List<Account> accountList = accountRepository.getAllObject("_impl");
		return transformAccountListToHashMap(accountList);
	}

	// @Restriced(permission = "")
    @Route(url="call/dailylimit/delete")
    public List<HashMap<String,Object>> delete(VMJExchange vmjExchange){
		if (vmjExchange.getHttpMethod().equals("OPTIONS")) {
			return null;
		}
		
		String idStr = (String) vmjExchange.getRequestBodyForm("");
		int id = Integer.parseInt(idStr);
		accountRepository.deleteObject(id);
		return getAll(vmjExchange);
	}
}
```

## Payment Gateway
To demonstrate how to implement the core and delta modules using WinVMJ Framework, we will use the Payment Gateway case study as an example, where Disbursement serves as the core module and Agent as the delta module.

To demonstrate the core module. The following picture illustrates the structure of the core module named Disbursement. This module, contains the shared functionality such as the main disbursement entity (`DisbursementImpl`), service logic (`DisbursementServiceImpl`), controller (`DisbursementResourceImpl`) and extensibility support through decorator patterns (e.g. `DisbursementService`, `DisbursemenServiceComponent` and `DisbursementServiceDecorator`). These classes define the core behavior that is common across all disbursement variants.

<img width="399" height="522" alt="Disbursement Full Eclipse" src="https://github.com/user-attachments/assets/ebcc6525-6bb2-4d00-995a-457f9e7a319b" />


## Core Module Implementation

### Factory Pattern
The factory pattern manages object creation and ensures the correct combination of core and delta components is instantiated based on the selected configuration, including the proper ordering of multiple delta modules when needed.


#### `DisbursementFactory` class
The `DisbursementFactory` is used to create an instance of the main module which is `Disbursement`. This can be used in the core module or delta module.

```java
public class DisbursementFactory {
    private static final Logger LOGGER = Logger.getLogger(DisbursementFactory.class.getName());

    public DisbursementFactory() {

    }

    public static Disbursement createDisbursement(String fullyQualifiedName, Object... base) {
        Disbursement record = null;
        try {
            Class<?> clz = Class.forName(fullyQualifiedName);
            Constructor<?>[] constructorList = clz.getDeclaredConstructors();
            Constructor<?> constructor = null;
            for (int i = 0; i < constructorList.length; i++) {
                try {
                constructor = constructorList[i];
                record = (Disbursement) constructor.newInstance(base);
                i = constructorList.length;
                } catch (IllegalArgumentException e) {
                    if (i < constructorList.length - 1) {
                        System.out.println("Trying other constructor");
                        continue;
                    } else {
                        throw e;
                    }
                }
            }
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to run: Check your constructor argument");
            System.exit(20);
        } catch (ClassCastException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to cast the object");
            System.exit(30);
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Decorator can't be applied to the object");
            System.exit(40);
        } catch (Exception e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            System.exit(50);
        }
        return record;
    }

}
```

#### `DisbursementResourceFactory` class
The `DisbursementResourceFactory` is used after the product composition phase to create resource layer objects. These objects are responsible for handling communication between the service layer and the external world. It is used within the product module, where all core and delta modules have already been composed. This ensures that the resource layer interacts with the fully assembled product logic.

```java
public class DisbursementResourceFactory {
    private static final Logger LOGGER = Logger.getLogger(DisbursementResourceFactory.class.getName());

    public DisbursementResourceFactory() {

    }

    public static DisbursementResource createDisbursementResource(String fullyQualifiedName, Object... base) {
        DisbursementResource resource = null;
        try {
            Class<?> clz = Class.forName(fullyQualifiedName);
            Constructor<?> constructor = clz.getDeclaredConstructors()[0];
            resource = (DisbursementResource) constructor.newInstance(base);
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of DisbursementResource.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to run: Check your constructor argument");
            System.exit(20);
        } catch (ClassCastException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of DisbursementResource.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to cast the object");
            System.exit(30);
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of DisbursementResource.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Decorator can't be applied to the object");
            System.exit(40);
        } catch (Exception e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of DisbursementResource.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            System.exit(50);
        }
        return resource;
    }

    public static boolean checkConfig(String fqn, Object base) {
        boolean isValid = true;
        if (fqn.equals(
                "paymentgateway.disbursement.resource.impl.DisbursementResourceImpl") ||
            fqn.equals(
                "paymentgateway.disbursement.resource.special.DisbursementResourceImpl")) {
            String baseName = base.getClass().getCanonicalName();
            isValid = baseName.equals("paymentgateway.disbursement.core.DisbursementResourceImpl");
        }
        return isValid;
    }
}
```

#### `DisbursementServiceFactory` class
The `DisbursementServiceFactory` is responsible for creating service layer objects within the product module, which is the part of the system that contains the business logic for Disbursement. It is used within the product module, ensuring that the service layer operates on the fully constructed core and delta components.

```java
public class DisbursementServiceFactory {
    private static final Logger LOGGER = Logger.getLogger(DisbursementServiceFactory.class.getName());

    public DisbursementServiceFactory() {

    }

    public static DisbursementService createDisbursementService(String fullyQualifiedName, Object... base) {
        DisbursementService record = null;
        try {
            Class<?> clz = Class.forName(fullyQualifiedName);
            Constructor<?> constructor = clz.getDeclaredConstructors()[0];
            record = (DisbursementService) constructor.newInstance(base);
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to run: Check your constructor argument");
            System.exit(20);
        } catch (ClassCastException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Failed to cast the object");
            System.exit(30);
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            LOGGER.severe("Decorator can't be applied to the object");
            System.exit(40);
        } catch (Exception e) {
            e.printStackTrace();
            LOGGER.severe("Failed to create instance of Disbursement.");
            LOGGER.severe("Given FQN: " + fullyQualifiedName);
            System.exit(50);
        }
        return record;
    }

    public static boolean checkConfig(String fqn, Object base) {
        boolean a = true;
        if (fqn.equals(
                "paymentgateway.disbursement.agent.DisbursementServiceImpl") ||
            fqn.equals(
                "paymentgateway.disbursement.international.DisbursementServiceImpl") ||
            fqn.equals(
                "paymentgateway.disbursement.special.DisbursementServiceImpl")) {
            String baseku = base.getClass().getCanonicalName();
            a = baseku.equals("paymentgateway.disbursement.core.DisbursementServiceImpl");
        }
        return a;
    }
}
```

### Model Layer

#### `Disbursement` Class
The model layer of the core module begins with the `Disbursement` interface, which defines the basic contract for all disbursement entities, including common methods like `getId()` and `setId()` as well as methods for getting and setting other essential fields like the amount, account number, status, vendor name, vendor generated ID, and createdAt timestamp.
```java
public interface Disbursement {
	public UUID getId();
	public void setId(UUID id);
        ....
}
```

#### `DisbursementResourceComponent` Class
The abstract class `DisbursementComponent`, which serves as the base entity and includes core attributes such as `userId`, `accountNumber`, `amount`, `bankCode`, `status`, and other metadata. 
```java
@Entity
@Table(name = "disbursement_comp")
@Inheritance(strategy = InheritanceType.JOINED)	
public abstract class DisbursementComponent implements Disbursement {
	@Id
	protected UUID id;
	protected int userId;
	protected String accountNumber;
	protected String bankCode;
	protected double amount;
	protected String status;
	protected String vendorName;
	protected String vendorGeneratedId;
	
	@CreationTimestamp
	@Column(name = "createdAt", updatable = false)
	protected Date createdAt;
	
	public DisbursementComponent() { }

	public DisbursementComponent(
		UUID id, 
		int userId, 
		String accountNumber, 
		double amount, 
		String bankCode,
		String status,
		String vendorName,
		String vendorGeneratedId
	) {
		this.id = id;
		this.userId = userId;
		this.accountNumber = accountNumber;
		this.amount = amount;
		this.bankCode = bankCode;
		this.status = status;
		this.vendorName = vendorName;
		this.vendorGeneratedId = vendorGeneratedId;
	}

	public abstract UUID getId();
	public abstract void setId(UUID id);
}
```

#### `DisbursementDecorator` Class
To support extensibility, the `DisbursementDecorator` class extends `DisbursementComponent` and wraps another `DisbursementComponent` instance, allowing subclasses to override or extend behavior using the decorator pattern. 
```java
public abstract class DisbursementDecorator extends DisbursementComponent {
    protected DisbursementComponent record;
    public DisbursementDecorator(DisbursementComponent record) {
        this.id = UUID.randomUUID();
        this.record = record;
    }
    public DisbursementDecorator() { }
    public UUID getId() {
        return record.getId();
    }
    public void setId(UUID id){
        record.setId(id);
    }
    ....
```

#### Core Resource Implementation
The `DisbursementImpl` class provides the concrete implementation of this base component and is used by default in the core module to represent disbursement records. 
```java
@Entity(name = "disbursement_impl")
@Table(name = "disbursement_impl")
public class DisbursementImpl extends DisbursementComponent {
	public DisbursementImpl( UUID id, int userId, String accountNumber, double amount, String bankCode, String status, String vendorName, String vendorGeneratedId ) {
		super(id, userId, accountNumber, amount, bankCode, status, vendorName, vendorGeneratedId);
	}
	public DisbursementImpl() { }
	public UUID getId(){
		return id;
	}
	public void setId(UUID id){
		this.id = id;
	}
	....
}
```

### Service Layer

#### `DisbursementService` Interface
Below illustrate the structure supporting the decorator pattern. The `DisbursementService` is an interface that defines the set of operations related to the disbursement processing, specifying the methods that must be implemented in this example is the `createDisbursement` method.
```java
public interface DisbursementService {
    Disbursement createDisbursement(Map<String, Object> requestBody, Map<String, Object> response);
    ....
}
```

#### `DisbursementServiceComponent` Class
The `DisbursementServiceComponent` provides an abstract base with shared behavior such as database access.
```java
public abstract class DisbursementServiceComponent implements DisbursementService {
    protected RepositoryUtil<Disbursement> Repository;
    public DisbursementServiceComponent() {
        this.Repository = new RepositoryUtil<Disbursement>(
                paymentgateway.disbursement.core.DisbursementComponent.class);
    }
    public abstract Disbursement createDisbursement(Map<String, Object> requestBody, Map<String, Object> response);
    ....
}
```

#### `DisbursementServiceDecorator` Class
The `DisbursementServiceDecorator` wraps the `DisbursementServiceComponent`, allowing delta modules to extend the behavior dynamically without modifying the core logic.
```java
public abstract class DisbursementServiceDecorator extends DisbursementServiceComponent {
    protected DisbursementServiceComponent record;
    public DisbursementServiceDecorator(DisbursementServiceComponent record){
        this.record = record;
    }
    public Disbursement createDisbursement(Map<String, Object> requestBody, Map<String, Object> response){
        return record.createDisbursement(requestBody, response);
    }
    ....
}
```

#### Core Logic Implementation
The following code snippet shows the `createDisbursement` method in the Disbursement core module service layer. It constructs a disbursement entity using the `DisbursementFactory` with the class type `DisbursementImpl` from the core module. This code handles the disbursement creation, including parsing inputs and setting status. This method represents one of the common functionality shared across all disbursement variants.

```java
public class DisbursementServiceImpl extends DisbursementServiceComponent {
    public Disbursement createDisbursement(Map<String, Object> requestBody, Map<String, Object> response){
        ....
        Disbursement disbursement = DisbursementFactory.createDisbursement(
            "paymentgateway.disbursement.core.DisbursementImpl",
            UUID.fromString(id),
            userId,
            account_number,
            amount,
            bank_code,
            status.toUpperCase(),
            vendorName,
            vendorGeneratedId
        );
        ....
    }
}
```

### Resource Layer

#### `DisbursementResource` Class
The resource layer `DisbursementResource` defines the interface for handling requests,
```java
public interface DisbursementResource {
    HashMap<String, Object> disbursement(VMJExchange vmjExchange);
}
```
#### `DisbursementResourceComponent` Class
The `DisbursementResourceComponent` serves as the abstract base controller
```java
public abstract class DisbursementResourceComponent implements DisbursementResource {
    public DisbursementResourceComponent() { }
    public abstract HashMap<String, Object> disbursement(VMJExchange vmjExchange);
}
```
#### `DisbursementResourceDecorator` Class
The `DisbursementResourceDecorator` allows the controller behavior to be extended without modifying core logic.
```java
public abstract class DisbursementResourceDecorator extends DisbursementResourceComponent {
    protected DisbursementResourceComponent record;
    public HashMap<String, Object> disbursement(VMJExchange vmjExchange) {
        return record.disbursement(vmjExchange);
    }
}
```

#### Core Resource Implementation
The `DisbursementResourceImpl` class is the concrete controller that exposes the endpoint via the @Route annotation, handles incoming payloads, delegates to the service layer for processing, and returns a structured response. This layered and decorator-based structure allows for flexible and modular extension across both the model and resource tiers.
```java
@Route(url = "call/disbursement", method = RequestMethod.POST)
public HashMap<String, Object> disbursement(VMJExchange vmjExchange) {
	Map<String, Object> requestBody = vmjExchange.getPayload(); 
	Disbursement result = disbursementServiceImpl.createDisbursement(requestBody);
	return result.toHashMap();
}
```


## Delta Module Implementation
The following picture illustrates the structure of the delta module named Agent, which introduces variability to the core module. This delta module includes specialized implementations of the service, controller, and model classes, each extending their respective decorators from the core disbursement module. The delta module employs the decorator pattern to extend the functionality of the core service without modifying it explicitly.

<img width="357" height="249" alt="Agent Eclipse" src="https://github.com/user-attachments/assets/143e8670-1b22-4f3b-a493-ae15cd958016" />

### Model Layer
The following code illustrates the model implementation for the Agent delta module. Rather than defining a standalone disbursement entity, it extends the core functionality by wrapping an existing `DisbursementComponent` using the decorator pattern. The class `AgentImpl` inherits from `DisbursementDecorator` and enriches the core disbursement model with Agent specific fields, namely `agent_id` and `direction`.

```java
@Entity(name = "agent_impl")
@Table(name = "agent_impl")
public class AgentImpl extends DisbursementDecorator {
	protected int agent_id;
	protected String direction;
	public AgentImpl(DisbursementComponent record, int agent_id, String direction) {
                super(record);
		this.agent_id = agent_id;
		this.direction = direction;
	}
	public AgentImpl() {
		super();
	}
	public int getAgentId() {
		return agent_id;
	}
	public void setAgentId(int agent_id) {
		this.agent_id = agent_id;
	}
	....
}
```

### Service Layer
The following code demonstrates the delta implementation for the Agent. Instead of creating a independent disbursement, it wraps the base disbursement from the core module, which contains additional fields such as `agent_id` and `direction`. The delta module decorates the core behavior and delegates part of the logic to the existing `record.createDisbursement()` method.

```java
public class DisbursementServiceImpl extends DisbursementServiceDecorator {
    public DisbursementServiceImpl(DisbursementServiceComponent record) {
    	super(record);
    }
    public Disbursement createDisbursement(Map<String, Object> requestBody, Map<String, Object> response) {
        ....
        Disbursement agentTransaction = DisbursementFactory.createDisbursement(
            "paymentgateway.disbursement.agent.AgentImpl",
            record.createDisbursement(requestBody, response),
            agent_id,
            direction
        );
        ....
    }
}
```

### Resource Layer
The following code demonstrates the Agent delta module extends the resource layer by decorating the core controller and injecting a specialized service. `DisbursementResourceImpl` inherits from `DisbursementResourceDecorator`, allowing it to wrap an existing `DisbursementResourceComponent` without modifying the core implementation. Inside its constructor, it instantiates a new `DisbursementServiceImpl` using the provided `recordService`, enabling the controller to delegate requests to a service tailored for the Agent context. 

```java
public class DisbursementResourceImpl extends DisbursementResourceDecorator {
	private DisbursementServiceImpl disbursementServiceImpl;

	public DisbursementResourceImpl(DisbursementResourceComponent recordController, DisbursementServiceComponent recordService) {
		super(recordController);
		this.disbursementServiceImpl = new DisbursementServiceImpl(recordService);
	}
}
```