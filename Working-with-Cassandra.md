## FOR MAC

Before proceeding to install Cassandra, we need Java, so install it via official oracle page.
After that for cassandra installation use brew:
```
Brew install cassandra
```
To start cassandra
```
Brew services start cassandra
```
To stop cassandra
```
Brew services stop cassandra
```
If cannot be stopped by above use
```
ps -ax | grep cassandra
pkill <p_num>
```