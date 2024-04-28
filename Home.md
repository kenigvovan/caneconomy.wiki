Mod provides API for money operations, which can be used by other mods or as standalone provider of basic player's accounts.<br>

EconomyHandler interface provides this functions:<br>
* bool newAccount(string account, Dictionary<string, object> additionalInfoNewAccount = null)<br>
     * try to create new account with provided id and additional info in dict
* bool updateAccount(string account, Dictionary<string, object> additionalInfoUpdateAccount = null)
     * change selected by implementation parameters of already existent account
* bool deleteAccount(string account)
     * remove account
* decimal getBalance(string account)
     * return balance of account, -1 if not found
* OperationResult withdraw(string account, decimal quantity)
     * try to take selected value from currentBalance of account
* OperationResult deposit(string account, decimal quantity)
     * try to add value to currentBalance
* OperationResult depositFromAToB(string accountA, string accountB, decimal quantity)
     * withdraw + deposit
* bool accountExist(string account)
     * check for account
