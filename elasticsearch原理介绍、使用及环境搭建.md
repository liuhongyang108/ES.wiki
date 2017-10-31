1. ES的安装与环境配置
    –  确保机器上已经安装了JDK7以上版本
    –  下载：官网下载地址：https://www.elastic.co/downloads/elasticsearch
    –  将下载后的文件解压到/opt/eshome(默认的es home，可更改)
    –  进入到bin文件夹下，执行“./elasticsearch -d”(-d表示在后台执行)   
安装结束后，访问  http://localhost:9200/，出现下面的返回结果。默认的cluster名为elasticsearch
{
  "name" : "SZtm6jM",
  "cluster_name" : "my-application",
  "cluster_uuid" : "X3odIXihSsOV7pE_IeEGzg",
  "version" : {
    "number" : "5.1.1",
    "build_hash" : "5395e21",
    "build_date" : "2016-12-06T12:36:15.409Z",
    "build_snapshot" : false,
    "lucene_version" : "6.3.0"
  },
  "tagline" : "You Know, for Search"
}

2. 用REST API 操作数据 
     Elasticsearch REST API可用于各种任务。有了它，可以管理索引，更改实例参数，检查节点 和群集状态，索引数据，搜索数据或者通过GET API检索文档 
➢	理解Elastic search的RESTfulAPI 
       在一个类REST的架构中，每个请求都指向地址路径所表示的一个具体对象。如果/books/是 一个图书馆中图书列表的引用，/books/1则引用ID为1的那本书。注意这些对象可以嵌套， /books/1/chapter/6表示图书馆的第一本书的第6章，等等 
➢	新建文档 
     尝试索引一些文档。例如，为博客建立某种内容管理系统(CMS)。     文章(article)是 
博客中的一个实体。 使用JSON标记，一个文档可以如下所示的例子来表示: 
    {
      "id": "1",
      "title": "New version of Elasticsearch released!",
      "content": "Version 1.0 released today!",
      "priority": 10,
      "tags": ["announce", "elasticsearch", "release"]
} 
可以看到，JSON文档包含一组字段，每个字段可以有不同的形式。在以上示例中，我们有 数字(priority)、文本(title)和字符串数组(tags)。Elasticsearch能猜出这些类型(因为JSON是半类型化的，例如，数字没有放在引号中)， 并自动定制这些数据在其内部结构中如何存储 。
   为示例文档建立索引，并使其可用于搜索。我们将使用一个名为blog的索引 和名为article的类型。为了把示例文档以给定类型、标识符为1建立在索引中，执行以下命令: 
curl -XPUT http://localhost:9200/blog/article/1 -d '{"title": "New version of Elasticsearch released!", content": "Version 1.0 released today!", "tags": ["announce", "elasticsearch", "release"] }' 
注意cURL命令的一个新选项:-d参数。此选项的值是将作为请求负载的文本，也即请求主 体(request body)。这样，我们可以发送附加信息，如文档定义。同时，注意唯一标识符(1)是 放在URL，而不是请求主体中。 
➢	检索文档 
        已经将实例存储在了文档中，现在尝试通过标识符检索。首先执行以下命令:
    curl -XGET http://localhost:9200/blog/article/1
Elasticsearch将返回类似下面的响应: { 
      "_index" : "blog",
      "_type" : "article",
      "_id" : "1",
      "_version" : 1,
      "exists" : true,
      "_source" : {
         "title": "New version of Elasticsearch released!",
         "content": "Version 1.0 released today!",
         "tags": ["announce", "elasticsearch", "release"]
         } 
}
在前面的响应中，除了索引、类型、标识符和版本，还可以看到说明“发现文件存在” 2 (exists属性)以及此文档来源(_source属性)的信息。如果没有找到文档，得到的响应如下所示: 
    {
      "_index" : "blog",
      "_type" : "article",
      "_id" : "9999",
      "exists" : false
} 
  因为没有找到文档，当然也就没有版本或来源的信息。
➢	更新文档 
      更新索引中的文档是一项更复杂的任务。在内部，Elasticsearch必须首先获取文档，从 _source属性获得数据，删除旧的文件，更改_source属性，然后把它作为新的文档来索引。它 如此复杂，因为信息一旦在Lucene的倒排索引中存储，就不能再被更改。Elasticsearch通过一个 带_update参数的脚本来实现它。这样就可以做比简单修改字段更加复杂的文档转换。下面用简 单的例子看看的工作原理。
     请记住之前建立的博客文章索引。为了更改其content字段，运行以下命令: 
curl -XPOST http://localhost:9200/blog/article/1/_update -d '{
  "script": "ctx._source.content = \"new content\""
}' 
Elasticsearch将返回如下响应: {"_index":"blog","_type":"article","_id":"1","_version":2} 
 更新操作执行成功了。为了确定，我们用它的标识符检索一下，执行如下命令:
 
curl -XGET http://localhost:9200/blog/article/1
Elasticsearch的响应应该包含修改过的content字段，事实的确如此，它包含如下信息: 
{
"_index" : "blog",
"_type" : "article",
"_id" : "1",
"_version" : 2,
"exists" : true,
"_source" : {
"title":"New version of Elasticsearch released!",
"content":"new content",
"tags":["announce","elasticsearch","release"]
} 
Elasticsearch修改了文章的content和该文档的版本号。注意，不必发送整个文档，只需发 送改变的部分。但是请记住，为了使用更新功能，需要使用_source字段。 
_source字段可以在生成索引过程中存储发送到Elasticsearch的原始JSON文档。默认情况下， _source字段会被开启，因为部分Elasticsearch功能依赖于这个字段(如局部更新功能)。除此之 外，当某字段没有存储时，_source字段可用作高亮功能的数据源。但如果不需要这样的功能， 可禁用_source字段避免存储开销。为此，需设置_source对象的enabled属性值为false，如 下所示: 
{ "book" : { 
    "_source" : {
      "enabled" : false
    },
    "properties" : {
. . . 
} } 
} 
排除字段和包含字段 
    还可以告诉Elasticsearch我们希望从_source字段中排除哪些字段，包含哪些字段。可以通 过在_source字段定义中添加includes或excludes属性来实现。如果想从_source中排除 author路径下的所有字段，映射将如下所示:
{ "book" : { 
        "_source" : {
          "excludes" : [ "author.*" ]
        },
        "properties" : {
. . . 
} } 
} 
关于文档更新，还有一点需要更新文档的一个字段，可以设置一个值用来 处理文档中没有该字段的情况。例如，想增加文档中的counter字段，而该字段不存在可以在请求中使用upsert节来提供字段的默认值。看下面的例子: 
    curl -XPOST http://localhost:9200/blog/article/1/_update -d '{
      "script": "ctx._source.counter += 1",
      "upsert": {
        "counter" : 0
      }
}' 
执行这个示例，Elasticsearch会在示例文档中添加一个值为0的counter字段。这是因为文档没有counter字段，而在更新请求中指定了upsert节。 
➢	删除文档 
删除文档的过程是类似的:需要使用DELETE请求类型发送一个适当的HTTP请求。例如，要删除示例文档，运行以下命令:
       curl -XDELETE http://localhost:9200/blog/article/1 
Elasticsearch的响应如下所示: {"found":true,"_index":"blog","_type":"article","_id":"1","_version":3}
找到并删除了该文档。 
➢	批量索引以提高索引速度 
     为了执行批量请求，Elasticsearch提供了_bulk端点，形式可以是/_bulk，也可以是/index_ name/_bulk，甚至是/index_name/type_name/_bulk。第二种和第三种形式定义了索引名称 和类型名称的默认值。可以在请求的信息行中省略这些属性，Elasticsearch将使用默认值。 
假设已经在documents.json文件中存储了数据，可以运行下面的命令将这些数据发送到 Elasticsearch: 
curl -XPOST 'localhost:9200/_bulk?pretty' --data-binary
  @documents.json
使用pretty这个参数仅仅是为了方便分析命令的响应。在这个例子 中，我们在curl中使用--data-binary参数，而不是使用-d，这很重要。这是因为标准的-d 参数忽略换行符，换行符在解析Elasticsearch的批量请求内容时很重要。 现在，来看看由Elasticsearch返回的响应:
    {
      "took" : 139,
      "errors" : true,
      "items" : [ {
        "_index" : "addr",
        "_type" : "contact", 3 "_id" : "1",
        "_version" : 1,
        "status" : 201
 } }, {
  "create" : {
    "_index" : "addr",
    "_type" : "contact",
    "_id" : "2",
    "_version" : 1,
    "status" : 201
} }, {
  "create" : {
    "_index" : "addr",
    "_type" : "contact",
    "_id" : "2",
    "status" : 409,
    "error" : "DocumentAlreadyExistsException[[addr][3]
       [contact][2]: document already exists]"
  }
}, { 
   "delete" : {
    "_index" : "addr",
    "_type" : "contact",
    "_id" : "4",
    "_version" : 1,
    "status" : 404,
    "found" : false
} }, {
  "delete" : {
    "_index" : "addr",
    "_type" : "contact",
    "_id" : "1",
    "_version" : 2,
    "status" : 200,
    "found" : true
} }]
}
每一个结果是items数组的一部分。简要对比这些结果和输入的数据:前 两个命令index和create执行得很顺利，而第三个操作失败了，因为想用一个已经存在于索引 中的标识符来创建一条记录。接下来的两个删除操作都成功了。注意，其中第一个操作试图删除 一个不存在的文档。Elasticsearch返回有关每个操作 的信息，因此对于大批量请求，响应也是巨大的。
    批量索引文件的大小存在限制，它被设定为100 MB，在Elasticsearch配置文件中可以通过 http.max_content_length属性来改变。这避免了请求过大时可能存在的请求超时及内存问题 

3.原理介绍
➢	分片和副本 
Elasticsearch索引是由一个或多个分片组成的，每个分片包含了文档集的 一部分。而且这些分片也可以有副本，它们是分片的完整副本。在创建索引的过程中，可以规定 应创建的分片及副本的数量。也可以忽略这些信息，并使用全局配置文件(elasticsearch.yml)定 义的默认值，或Elasticsearch内部实现的默认值。如果我们依赖Elasticsearch的默认值，索引结束 时将得到5个分片及1个副本,简单来说，操作结束时，将有10个Lucene索引分布 在集群中。 
在具有许多物理节点的系统中，可以把分片和副本放置于不同节点上， 从而发挥更多处理能力(如磁盘I/O或CPU) 。
	 更多分片使索引能传送到更多服务器，意味着可以处理更多文件，而不会降低性能。  
	 更多分片意味着获取特定文档所需的资源量会减少，因为相较于部署更少分片时，存储在单个分片中的文件数量更少。
		更多分片意味着搜索索引时会面临更多问题，因为必须从更多分片中合并结果，使得查   询的聚合阶段需要更多资源。
	 更多副本会增强集群系统的容错性，因为当原始分片不可用时，其副本将替代原始分片  发挥作用。只拥有单个副本，集群可能在不丢失数据的情况下遗失分片。当有两个副本时，即使丢失了原始分片及其中一个副本，一切工作仍可以很好地持续下去。
	  更多副本意味着查询吞吐量将会增加，因为执行查询可以使用分片或分片的任一副本 
➢	创建索引介绍 
       默认情况下，Elasticsearch会在所有索引的分片中均匀地分配文档。在创建索引的过程中，当你发送文档时，Elasticsearch会根据文档的标识符，选择文档应编 入索引的分片。默认情况下，Elasticsearch计算文档标识符的散列值，以此为基础将文档放置于 一个可用的主分片上。接着，这些文档被重新分配至副本。下面的流程图简单演示了索引在默认 情况下是如何工作的: 
 
➢	默认搜索过程 
   查询发送到Elasticsearch的一个节点，Elasticsearch将会根据搜索类型来执行查询。通常意味着它首先查询所有节点得到标识符和匹配文档的得分， 接着发送一个内部查询，但仅发送到相关的分片(包含所需文档的分片)，最后获取所需文档来 构建响应。 
   以下视图简单演示了在搜索过程中默认路由的工作方式:
       
4.Elasticsearch集群配置
➢	节点发现
       启动一个Elasticsearch节点时，该节点会开始寻找具有相同集群名字并且可见的主节点。如 果找到主节点，该节点加入一个已经组成了的集群;如果没有找到，该节点成为主节点(如果配 置允许)。形成集群和寻找节点的过程称为发现。负责发现的模块有两个主要目的:选出一个主 节点和发现集群中的新节点 。Elasticsearch允许使用zen发现，它提供了多播和单播发现。多播(http://en.wikipedia.org/wiki/Multicast)是指在单个传输中将消息传递到一组计算机中。单播(http://en.wikipedia.org/wiki/Unicast)指的是一次只通过网络传输 单条消息到单个主机上。 
    网络能否处理多播消息。如果它可以，使用多播将更简单。如果你的网络不能处理多播，使用单播发现。使用单播发现的原因是安全:不想任何节点误加入的集群中。 
➢	配置主节点和数据节点	
默认情况下，Elasticsearch允许节点同时成为主节点和数据节点。但在特定情况下，可能希望有只保存数据的工作节点，以及只处理请求和管理集群的主节点。一种情形是当需要处理大量的数据，这时数据节点应该尽可能地高性能。为了把节点设置成只保存数据，需要告诉 Elasticsearch，不希望这些节点成为主节点。
       在elasticsearch.yml配置文件中添加如下属性: 
         node.master: false
         node.data: true
       为设置节点不保存数据，在elasticsearch.yml配置文件中添加如下属性: 
        node.master: true
        node.data: false
      注意，如果不设置的话，node.master和node.data默认都为true。 
➢	主节点选取的配置 
创建了一个包含10个节点的集群。一切工作正常，直到有一天你的网络出现故障， 有三个节点从集群中开连接，但它们仍然能互相看见对方。由于zen发现机制和主节点选取的过程， 开的三个节点中选出了一个新的主节点，你最终有了两个名字相同的集群，各自都有一 个主节点。这样的情况称为 (split-brain)，你必须尽可能避免。当发生时，你有两个(或 更多)不会互相连接的集群，直到网络(或其他任何)问题得到修复。 防止脑裂发生，Elasticsearch提供discovery.zen.minimum_master_nodes属性。该属性定义的是为了形成一个集群，有主节点资格并互相连接的节点的最小数目。如果把discovery.zen.minimum_master_nodes属性设置为所有可用节点个数加1的 50%(在我们的例子中即是6)，将只会有一个集群。因为如果网络正常，我们将有10 个节点，多于6个，这些节点将成为一个集群。3个节点开连接后，第一个集群仍然在运行。然而，因为只有3个开连接，小于6个，它们将无法选出一个新的主节点，只能等待重新连回原来集群。 
➢	设置集群名
在elasticsearch.yml文件设置cluster.name属性，Elasticsearch将使用默认值: elasticsearch。 
       1. 配置单播 
          因为单播的工作方式，我们需要指定至少一个接收单播消息的主机 。
在elasticsearch.yml 文件中添加discovery.zen.ping.unicast.hosts属性中指定所有形成集群的主机。指定所有主机不是必须的，只需要提供足够多的主机以保证最少有一个能工作。如果希望指定192.168.1.1、192.168.1.2和192.168.1.3 主机，可以用下面的方法来设置上述属性: 
discovery.zen.ping.unicast.hosts: 192.168.2.1:9300, 192.168.2.2:9300, 192.168.2.3:9300 
也可以定义一个Elasticsearch可以使用的端 范围，例如，从9300到9399端 ，指定以下命令行: 
discovery.zen.ping.unicast.hosts: 192.168.2.1:[9300-9399], 192.168.2.2:[9300-9399], 192.168.2.3:[9300-9399] 
注意，主机之间用号隔开，并指定了预计用于单播消息的端口。

➢	节点的ping设置 
        ping是一个节点间发送的信号， 用来检测它们是否还在运行以及可以响应。主节点会ping集群中的其他节点，其他节点也会ping 主节点。可以设置下面的属性。 
discovery.zen.fd.ping_interval:该属性默认为1s(1秒钟)，指定了节点互相ping 的时间间隔。 
discovery.zen.fd.ping_timeout:该属性默认为30s(30秒钟)，指定了节点发送ping 信息后等待响应的时间，超过此时间则认为对方节点无响应。 
discovery.zen.fd.ping_retries:该属性默认为3，指定了重试次数，超过此次数 则认为对方节点已停 工作。 
如果遇到到网络问题，或者知道节点需要更多的时间来等待ping响应，可以调整参数。 
➢	恢复控制 
       Elasticsearch允许配置何时启动最 的恢复过程。恢复是 始 化所有分片和 本的过程，从事务日志中读取所有数据，并应用到分片上。基本上，这是启动 Elasticsearch所需的一个过程。 
       假设有一个由10个Elasticsearch节点组成的集群。应该通知Elasticsearch的节点数目，设置gateway.expected_nodes属性为10。告知Elasticsearch有资格来保存数据且可以被选为主节点的期望节点数目。集群中节点的数目等于gateway.expected_nodes属性值时， Elasticsearch将立即开始恢复过程。 
也可以在8个节点之后开始恢复，设置gateway.recover_after_nodes属性为8。可以将 它设置为任何我们想要的值，但应该把它设置为一个值以确保集群状态快照的最新版本可用，一般在大多数节点可用时开始恢复。 
希望gateway在集群形成后的10分钟以后开始恢复，因此设置 gateway.recover_after_time 属性为10m 。gateway模块,在 gateway. recover_after_nodes属性指定数目的节点形成集群之后，需要等待多长时间再开始恢复。如果我们知道网络很慢，想让节点之间的通信变得稳定时，可能需要这样做。 
上述属性值都应该设置在elasticsearch.yml配置文件中，如果想设置上面的值，则最终在文件中得到下面的片段: 
gateway.recover_after_nodes: 8
gateway.recover_after_time: 10m
gateway.expected_nodes: 10
额外的gateway恢复选项，除了提到的选项，Elasticsearch还允许做一些控制。额外的选项如下。 
1.	gateway.recover_after_master_nodes:这个属性跟gateway_recover_after_ nodes属性类似。它指定了多少个有资格成为主节点的节点在集群中出现时才开始启动恢 复，而不是指定所有节点。  
2.	gateway.recover_after_data_nodes:这个属性也跟gateway_recover_after_ nodes属性类似。它指定了多少个数据节点在集群中出现时才开始启动恢复。  
3.	gateway.expected_master_nodes:这个属性跟gateway.expected_nodes属性类 似，它指定了希望多少个有资格成为主节点的节点出现，而不是所有的节点。 
4.	 gateway.expected_data_nodes:这个属性也跟gateway.expected_nodes属性类 似，它指定了你期望出现在集群中的数据节点的个数。 
➢	高查询和高索引吞吐量准备Elasticsearch集群 
1.	选择正确的存储
   一般来说，如果运行的是64 位操作系统，你应该选择mmapfs。如果没有运行64位操作系统，为UNIX系统选择niofs，为 Windows系统选择simplefs。如果你可以容忍一个易失的存储，但希望它非常快，可以看看 memory存储，它会给你最好的索引访问性能，但需要足够的内存来处理所有索引文件、索引和 查询。 
    2. 索引刷新率 
       应该注意的第二件事是索引刷新率。刷新率指定文档多快可以对搜索操作可见。等式非常简单: 新率越快，查询越慢，索引吞吐量越低。如果允许有一个较慢的刷新率，如 10s或30s，设置它是不错的。这使得Elasticsearch 受的压力更少，因为内部对象重新打开的频率更低，因此，将有更多的资源用于索引和查询。 
   3. 优化线程池 
     调整默认线程 ，尤其是查询操作。在性能测试之后，你通常看到集群上的查询不堪重负，这时应该开始拒绝请求。在大多数情况下，最好是立刻拒绝该请求，而不是把它放到队列并强制应用程序等待很长时间请求处理。 
cache:这是无限制的线程 ，为每个传入的请求创建一个线程。 fixed:这是一个有着 定大小的线程 ，大小由size属性指定，允许你指定一个队列 (使用queue_size属性指定)用来保存请求，直到有一个空 的线程来执行请求。如果 
Elasticsearch无法把请求放到队列中(队列 了)，该请求将被 。 有很多线程 (可以使用type属性指定要配置的线程类型)，然而，对于性能来说，最重要 
的是下面几个。 index:此线程 用于索引和删除操作。它的类型默认为fixed，size默认为可用处理 
器的数量，队列的size默认为300。 
search:此线程 用于搜索和计数请求。它的类型默认为fixed，size默认为可用处理 器的数量 以3，队列的size默认为1000。 
suggest:此线程 用于建议器请求。它的类型默认为fixed，size默认为可用处理器 的数量，队列的size默认为1000。 
get:此线程 用于实时的GET请求。它的类型默认为fixed，size默认为可用处理器的 数量，队列的size默认为1000。 
bulk:你可以猜到，此线程 用于批量操作。它的类型默认为fixed，size默认为可用 处理器的数量，队列的size默认为50。 
percolate:此线程 用于预匹配器操作。它的类型默认为fixed，size默认为可用处 理器的数量，队列的size默认为1000。    
例子，把用于索引操作的线程 配置成fixed类型，大小为100，队列大小为500，我们 将在elasticsearch.yml配置文件中设置如下属性: 
threadpool.index.type: fixed
threadpool.index.size: 100
threadpool.index.queue_size: 500

4. 优化合并过程 
   合并过程同样在很大程度上取决于你的用例，以及若干因素，例如是否正在索引、你添加了多少数据以及做这些操作的频率。一般来说，记住查询多个段跟查询数量更少的段相比更慢。但是，想要段的数目更少，你需要 出更多的合并代价。 
通常来说，如果想查询更快，应该以索引中更少的段为目标。如果想索引更快，应该有更多的段。如果你想 具两者，就要找到两者之间的 点，让合并不会太频繁但又不会导致大量 的段。使用并行合并调度器并调整默认调节值，使I/O子系统不会被合并淹没。 
5. 字段数据缓存和断路器 
   默认情况下，Elasticsearch中的字段数据缓存是无限的。这很危险，尤其在很多字段上使用 切面或排序时。如果字段基数很高，可能会内存不足。 
有两个不同因子可以调节，来确保不会遇到内存不足错误。首先，可以限制字段数据缓存的大小。其次是断路器，通过它可以很容易地配置成在加载过多数据时抛出一个异常。两者结合可以确保不会遇到内存问题。 
当数据字段缓存的大小不足以处理切面或排序请求时，Elasticsearch将从中移除数据。这将影响查询性能，因为加载字段数据信息是低效的。认为宁愿让查询慢，也不能由于内存不足错误而导致集群不工作。 
6. 索引的内存缓冲区 
   用于索引缓冲区的可用内存越(indices.memory.index_buffer_size属性)， Elasticsearch可以在内存中保存的文档也越多。但是，我们当然不想Elasticsearch 用100%的可用 内存。默认情况下，该属性被设置为10%，但如果 的需要更高的索引比例，你可以提高这个百 分比。我们见过一些关注数据索引的集群，把该属性设为30%，确实是有 的。 
7. 优化事务日志
   Elasticsearch有个内部模块称为translog(http://www.elasticsearch.org/ guide/en/elasticsearch/reference/current/index-modules-translog.html)。它是分片上的结构，为预写 日志(http://en.wikipedia.org/wiki/Write-ahead_logging)服务。 
基本上，它允许Elasticsearch为GET操作公开最新的更新，确保数据持久性，并优化对Lucene 索引的写入。 默认情况下，Elasticsearch在事务日志中保存最多5000次操作，同时最大不超过200 mb。但如 果想要更高的索引吞吐量，又可以 数据对搜索操作不可见的时间更长，就可以提高这个默认值。 通 过 index.translog.flush_threshold_ops 和 index.translog.flush_threshold_size 属性(两者都是索引上的设置，可以用Elasticsearch API实时更新)，可以设置保存在事务日志中的 最大操作数和最大的大小。我们见过一些部 把这个属性值设成默认值的10 。 
要记住一件事，如果发生故障，对于有更大事务日志的分片，其 始化当然也更慢，因为 Elasticsearch需要在分片可用之前处理事务日志中的所有信息。 
8. 看到索引中的段开始增长，而不想这样，请调整合并 。当你看到合并使用过多的I/O资源， 并影响了整体性能，请调整你的调节。只是要记住，调整不是一次性的;数据会增加，查询数目也会增加，要不断适配它。 
5. elasticsearch-sql支持
•	SQL Select
•	SQL Delete
•	SQL Where
•	SQL Order By
•	SQL Group By
•	SQL AND & OR
•	SQL Like
•	SQL COUNT distinct
•	SQL In
•	SQL Between
•	SQL Aliases
•	SQL Not Null
•	SQL(ES) Date
•	SQL avg()
•	SQL count()
•	SQL last()
•	SQL max()
•	SQL min()
•	SQL sum()
•	SQL Nulls
•	SQL isnull()
•	SQL now()
•	SQL floor
•	SQL split
•	SQL trim
•	SQL log
•	SQL log10
•	SQL substring
•	SQL round
•	SQL sqrt
•	SQL concat_ws
•	SQL union and minus

