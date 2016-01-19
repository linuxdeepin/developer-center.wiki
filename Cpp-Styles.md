
#Class:

```
class DActionServer
{
public:
    DActionServer();
    int run(int port, char* argv[]);
    int run(int port);
    int signalServer();
    void test();
    void initDatabase();
    void selectDatabase(QString className, QString functionName);
    QByteArray getLowlevelSymbol(QString className, QString functionName);

    int epoll_listening_fd;
    int epoll_connections_fd;
    int listening_fd;
    int number_of_requests;

};
```
#Struct:
```
struct DThreadData{
    long thread_id;
    DActionServer * ptr;

};

```
#For:

```
for(int i = 0; i < size; i++)
{
    doSomeThing();
}
```

#value
```
int m_size;
int m_userID;
int m_inputType
```
