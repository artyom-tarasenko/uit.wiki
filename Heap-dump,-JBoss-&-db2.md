Filter regex:

DB2 prepared Statements:
^[cC][oO][mM]\.ibm\.db2\.jcc\.am\.k4.*

### Find InternalManagedConnectionPool "Pxx-LOOKUP"

jndiName *is* a string, but still it needs toString() to make it an OQL string I guess.

```SELECT * FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE imcp.clf.jndiName.toString()="Pxx-LOOKUP"```

InternalManagedConnectionPool has the connectionCounter org.jboss.resource.connectionmanager.InternalManagedConnectionPool$Counter which counts created and destroyed connections:

```SELECT (imcp.connectionCounter.created - imcp.connectionCounter.destroyed) FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE (imcp.clf.jndiName.toString() = "Pxx-LOOKUP")```

checkedOut is a HashSet containing the connections currently in use

```SELECT objects imcp.checkedOut FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE imcp.clf.jndiName.toString()="Pxx-LOOKUP"```

In [OQL](https://help.eclipse.org/2019-12/index.jsp?topic=%2Forg.eclipse.mat.ui.help%2Freference%2Foqlsyntaxselect.html&cp%3D38_4_2_0) Sets can be flatened as arrays:

```SELECT objects imcp.checkedOut[0:-1] FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE imcp.clf.jndiName.toString()="Pxx-LOOKUP"```

Which gives us a lot of org.jboss.resource.connectionmanager.NoTxConnectionManager$NoTxConnectionEventListener.

ConnectionEventListener (cel) has a ManagedConnection mc which has a reference to a db2 connection (com.ibm.db2.jcc.t4.b) in the field con. The db2 connection has a field openStatements_.

```SELECT OBJECTS cel.mc.con.openStatements_ FROM OBJECTS (SELECT objects imcp.checkedOut[0:-1] FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE imcp.clf.jndiName.toString()="Pxx-LOOKUP") cel```

each instance of openStatements_ (os) is a java.util.LinkedList. Let's look at the last element (-1) of each list:

```SELECT OBJECTS os[-1:-1] from objects (SELECT OBJECTS cel.mc.con.openStatements_ FROM OBJECTS (SELECT objects imcp.checkedOut[0:-1] FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE imcp.clf.jndiName.toString()="Pxx-LOOKUP") cel) os```

They are prepared statements of com.ibm.db2.jcc.am.k4 class. Looks like the SQL string is in the cb field (maybe "d" is the same)

```select objects k4.cb from  objects (SELECT OBJECTS os[-1:-1] from objects (SELECT OBJECTS cel.mc.con.openStatements_ FROM OBJECTS (SELECT objects imcp.checkedOut[0:-1] FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE imcp.clf.jndiName.toString()="Pxx-LOOKUP") cel) os) k4```

Or make them QOL strings:

```SELECT k4.cb.toString() FROM OBJECTS ( SELECT OBJECTS os[-1:-1] FROM OBJECTS ( SELECT OBJECTS cel.mc.con.openStatements_ FROM OBJECTS ( SELECT OBJECTS imcp.checkedOut[0:-1] FROM INSTANCEOF org.jboss.resource.connectionmanager.InternalManagedConnectionPool imcp WHERE (imcp.clf.jndiName.toString() = "Pxx-LOOKUP") ) cel  ) os  ) k4```

voilà

### Other relevant stuff

db2 last statement ([-1:-1]) for the connections from the pool using the object id (not generic, just in case):

```
SELECT objects k4 FROM OBJECTS ( SELECT OBJECTS os[-1:-1] FROM OBJECTS ( SELECT OBJECTS cel.mc.con.openStatements_ FROM OBJECTS ( SELECT OBJECTS s[0:-1] FROM OBJECTS 6429057 s  ) cel  ) os WHERE (os.size > 0) ) k4 
```

### Irrelevant stuff

Unused JBoss cached preparedStatements
```
SELECT * FROM INSTANCEOF org.jboss.resource.adapter.jdbc.jdk6.CachedPreparedStatementJDK6 cps where cps.inUse.value_=0 
```
