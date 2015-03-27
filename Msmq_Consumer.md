 class Program
    {
        static System.Messaging.MessageQueue objMessageQueue;
        static System.Messaging.Message objMqMessage = new System.Messaging.Message();

        static void Main(string[] args)
        {
            //push();
            pop();
        }

        private static void pop()
        {
            //if Queue exists 
            if (MessageQueue.Exists(@".\Private$\MyQueueTest"))
            {
                objMessageQueue = new System.Messaging.MessageQueue(@".\Private$\MyQueueTest");
                objMessageQueue.SetPermissions("Everyone", MessageQueueAccessRights.FullControl);
            }
            else// else create the Queue
            {
                objMessageQueue = MessageQueue.Create(@".\Private$\MyQueueTest");
                objMessageQueue.SetPermissions("Everyone", MessageQueueAccessRights.FullControl);
            }

            objMessageQueue.Purge();
            while (true)
            {
                try
                {
                    {
                        byte[] bt = new byte[10];
                        objMqMessage = objMessageQueue.Receive();//Receive the first message available in the Queue
                        if (objMqMessage.Label.ToUpper() == "MYDATA")//checks for the lable with name "MYDATA"
                        {
                            //sets the formatter used to deserialize an object from the message body
                            objMqMessage.Formatter = new XmlMessageFormatter(new Type[] { typeof(List<TK>) });
                            var popValue = objMqMessage.Body;
                        }
                    }
                }
                catch (Exception Ex)
                {
                }
            }
        }
    }

    [Serializable]
    public class TK
    {
        public string Name { get; set; }

        public int Age { get; set; }
    }