 class Program
    {
        static System.Messaging.MessageQueue objMessageQueue;
        static System.Messaging.Message objMqMessage = new System.Messaging.Message();

        static void Main(string[] args)
        {
            push();
            Console.ReadLine();
        }

        private static void push()
        {
            //Checking whetere the MyTestQueue exists, if not create it.
            if (MessageQueue.Exists(@".\Private$\MyQueueTest"))
                objMessageQueue = new System.Messaging.MessageQueue(@".\Private$\MyQueueTest");
            else
                objMessageQueue = MessageQueue.Create(@".\Private$\MyQueueTest");

            var tk = new TK
            {
                Name = "123:" + DateTime.Now.ToString(),
                Age = 22
            };

            var tk2 = new TK
            {
                Name = "James:" + DateTime.Now.ToString(),
                Age = 31
            };

            List<TK> lst = new List<TK>();
            lst.Add(tk);
            lst.Add(tk2);
            objMqMessage.Body = lst;// Assigning the value to message
            objMqMessage.Label = "MYDATA";// Assigning the Label to message
            if (objMqMessage != null)
            {
                objMessageQueue.Send(objMqMessage);//Storeing the value in //Queue
            }
        }
    }

    [Serializable]
    public class TK
    {
        public string Name { get; set; }

        public int Age { get; set; }
    }