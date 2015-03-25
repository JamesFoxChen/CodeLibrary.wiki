`    public class SolrHelper
    {
        /// <summary>
        /// solr查询
        /// </summary>
        /// <param name="query">查询字符串</param>
        /// <param name="start">搜索结果起始Index</param>
        /// <param name="rows">取多少行</param>
        /// <returns></returns>
        public static SolrModel SolrQuery(string query, int start, int rows)
        {
            var solr = Microsoft.Practices.ServiceLocation.ServiceLocator.Current.GetInstance<SolrNet.ISolrOperations<SolrScheme>>();
            //var solrQuery = new SolrNet.SolrQueryByField("title", query);
            //var solrQuery = new SolrNet.SolrQuery("title:" + query + " content:" + query);
            var solrQuery = new SolrNet.SolrQuery(query);

            var hp = new SolrNet.Commands.Parameters.HighlightingParameters()
            {
                Fields = new string[] { "title", "content" },
                BeforeTerm = "[BeforeTermTag]",
                AfterTerm = "[AfterTermTag]",
                Fragsize = 100,
                MergeContiguous = true,
                Snippets = 4
            };

            var queryOptions = new SolrNet.Commands.Parameters.QueryOptions()
            {
                Start = start,
                Rows = rows,
                Highlight = hp
            };

            var solrQueryResults = solr.Query(solrQuery, queryOptions);
            SolrProcess process = new SolrProcess();
            SolrModel model = new SolrModel();
            model.Model = process.Process(solrQueryResults);
            model.totalCount = solrQueryResults.NumFound;
            return model;

        }



        /// <summary>
        /// solr查询(edismax)
        /// </summary>
        /// <param name="query">查询字符串</param>
        /// <param name="start">搜索结果起始Index</param>
        /// <param name="rows">取多少行</param>
        /// <returns></returns>
        public static SolrModel SolrQueryEdismax(string query, int start, int rows)
        {
            var solr = ServiceLocator.Current.GetInstance<ISolrOperations<SolrScheme>>();

            var solrQuery = new SolrQuery(query);

            var hp = new HighlightingParameters
            {
                Fields = new[] { "title", "content" },
                BeforeTerm = "[BeforeTermTag]",
                AfterTerm = "[AfterTermTag]",
                Fragsize = 100,
                MergeContiguous = true,
                Snippets = 4
            };

            var ep = new Dictionary<string, string>
            { 
                { "defType", "edismax" },
                { "qf", "title^100 content" }
            };

            var queryOptions = new QueryOptions
            {
                Start = start,
                Rows = rows,
                Highlight = hp,
                ExtraParams = ep
            };

            var solrQueryResults = solr.Query(solrQuery, queryOptions);
            SolrProcess process = new SolrProcess();
            SolrModel model = new SolrModel();
            model.Model = process.Process(solrQueryResults);
            model.totalCount = solrQueryResults.NumFound;
            return model;
        }

        /// <summary>
        /// solr查询(edismax，提升新文档排名)
        /// </summary>
        /// <param name="query">查询字符串</param>
        /// <param name="start">搜索结果起始Index</param>
        /// <param name="rows">取多少行</param>
        /// <returns></returns>
        public static SolrModel SolrQueryEdismaxWithBoostOnNewDocs(string query, int start, int rows)
        {
            var solr = ServiceLocator.Current.GetInstance<ISolrOperations<SolrScheme>>();

            var solrQuery = new SolrQuery(query);

            var hp = new HighlightingParameters
            {
                Fields = new[] { "title", "content" },
                BeforeTerm = "[BeforeTermTag]",
                AfterTerm = "[AfterTermTag]",
                Fragsize = 100,
                MergeContiguous = true,
                Snippets = 4
            };

            var ep = new Dictionary<string, string>
            { 
                { "defType", "edismax" },
                { "qf", "title^100 content" },
                { "bf", "product(10000,recip(ms(NOW,date),3.16e-11,1,1))"}
            };

            var queryOptions = new QueryOptions
            {
                Start = start,
                Rows = rows,
                Highlight = hp,
                ExtraParams = ep
            };

            var solrQueryResults = solr.Query(solrQuery, queryOptions);
            SolrProcess process = new SolrProcess();
            SolrModel model = new SolrModel();
            model.Model = process.Process(solrQueryResults);
            model.totalCount = solrQueryResults.NumFound;
            return model;
        }

        /// <summary>
        /// solr查询(edismax，带时间范围)
        /// </summary>
        /// <param name="query">查询字符串</param>
        /// <param name="startTime">起始时间(null代表无限制)</param>
        /// <param name="endTime">截止时间(null代表无限制)</param>
        /// <param name="start">搜索结果起始Index</param>
        /// <param name="rows">取多少行</param>
        /// <returns></returns>
        public static SolrModel SolrQueryEdismaxWithTimeRange(string query, DateTime? startTime, DateTime? endTime, int start, int rows)
        {
            var solr = ServiceLocator.Current.GetInstance<ISolrOperations<SolrScheme>>();

            var startTimeString = startTime.HasValue ? ((DateTime)startTime).ToString("yyyy-MM-ddTHH:mm:ssZ") : "*";
            var endTimeString = endTime.HasValue ? ((DateTime)endTime).ToString("yyyy-MM-ddTHH:mm:ssZ") : "*";
            var queryString = string.Format("({0}) AND tstamp:[{1} TO {2}]", query, startTimeString, endTimeString);

            var solrQuery = new SolrQuery(queryString);

            var hp = new HighlightingParameters
            {
                Fields = new[] { "title", "content" },
                BeforeTerm = "[BeforeTermTag]",
                AfterTerm = "[AfterTermTag]",
                Fragsize = 100,
                MergeContiguous = true,
                Snippets = 4
            };

            var ep = new Dictionary<string, string>
            { 
                { "defType", "edismax" },
                { "qf", "title^100 content" }
            };

            var queryOptions = new QueryOptions
            {
                Start = start,
                Rows = rows,
                Highlight = hp,
                ExtraParams = ep
            };

            var solrQueryResults = solr.Query(solrQuery, queryOptions);
            SolrProcess process = new SolrProcess();
            SolrModel model = new SolrModel();
            model.Model = process.Process(solrQueryResults);
            model.totalCount = solrQueryResults.NumFound;
            return model;
        }

        /// <summary>
        /// solr查询(edismax, 按日期降序)
        /// </summary>
        /// <param name="query">查询字符串</param>
        /// <param name="start">搜索结果起始Index</param>
        /// <param name="rows">取多少行</param>
        /// <returns></returns>
        public static SolrModel SolrQueryEdismaxOrderByDate(string query, int start, int rows)
        {
            var solr = ServiceLocator.Current.GetInstance<ISolrOperations<SolrScheme>>();

            var solrQuery = new SolrQuery(query);

            var hp = new HighlightingParameters
            {
                Fields = new[] { "title", "content" },
                BeforeTerm = "[BeforeTermTag]",
                AfterTerm = "[AfterTermTag]",
                Fragsize = 100,
                MergeContiguous = true,
                Snippets = 4
            };

            var ep = new Dictionary<string, string>
            { 
                { "defType", "edismax" },
                { "qf", "title^100 content" },
                { "bf", "product(10000,recip(ms(NOW,date),3.16e-11,1,1))"}
            };

            var ob = new List<SortOrder>
            {
                new SortOrder("date", Order.DESC) 
            };
            var queryOptions = new QueryOptions
            {
                Start = start,
                Rows = rows,
                Highlight = hp,
                OrderBy = ob,
                ExtraParams = ep
            };
            var solrQueryResults = solr.Query(solrQuery, queryOptions);
            SolrProcess process = new SolrProcess();
            SolrModel model = new SolrModel();
            model.Model = process.Process(solrQueryResults);
            model.totalCount = solrQueryResults.NumFound;
            return model;
        }

        /// <summary>
        /// 通过url删除solr索引
        /// </summary>
        /// <param name="id"></param>
        /// <returns></returns>
        public static string DeleteSolrById(string id)
        {
            try
            {

                string strHttp = WebConfigHelper.GetAppSetting("SolrAddress");
                strHttp += @"update?stream.body=<delete><query>url:""";
                strHttp += HttpUtility.UrlEncode(EscapeQueryChars(id).Replace("&", "&amp;"));
                strHttp += @"""</query></delete>&stream.contentType=text/xml;charset=utf-8&commit=true";
                var httpWebRequest = WebRequest.Create(strHttp) as HttpWebRequest;
                var result = httpWebRequest.GetResponse() as HttpWebResponse;
                return "";
            }
            catch (Exception ex)
            {
                return ex.Message;
            }
        }

        /// <summary>
        /// 还原已经删除的文章
        /// </summary>
        /// <param name="entity"></param>
        /// <returns></returns>
        public static bool RecoverSolr(SolrScheme entity)
        {
            bool rtn = true;
            try
            {
                string url = WebConfigHelper.GetAppSetting("SolrAddress") + "update";
                var postData = new StringBuilder();
                postData.Append("stream.body=<add><doc>");
                postData.Append(String.Format(@"<field name=""id"">{0}</field>", NoHtml(entity.Id)));
                postData.Append(string.Format(@"<field name=""segment"">{0}</field>", entity.Segment));
                postData.Append(string.Format(@"<field name=""boost"">{0}</field>", entity.Boost));
                postData.Append(String.Format(@"<field name=""digest"">{0}</field>", entity.Digest));
                postData.Append(String.Format(@"<field name=""tstamp"">{0}</field>", ToUtcTime(entity.Tstamp.ToString())));
                postData.Append(String.Format(@"<field name=""url"">{0}</field>", NoHtml(entity.Url)));
                postData.Append(String.Format(@"<field name=""rss"">{0}</field>", NoHtml(entity.Rss)));
                postData.Append(String.Format(@"<field name=""title"">{0}</field>", NoHtml(entity.Title)));
                postData.Append(String.Format(@"<field name=""content"">{0}</field>", NoHtml(entity.Content)));
                postData.Append(String.Format(@"<field name=""publishedDate"">{0}</field>", ToUtcTime(entity.PublishedDate.ToString())));
                postData.Append(String.Format(@"<field name=""date"">{0}</field>", ToUtcTime(entity.Date.ToString())));
                postData.Append(String.Format(@"<field name=""isrss"">{0}</field>", entity.IsRss));
                postData.Append("</doc></add>&stream.contentType=text/xml;charset=utf-8&commit=true");

                var myRequest = WebRequest.Create(url);
                myRequest.Method = "POST";
                myRequest.ContentType = "application/x-www-form-urlencoded";
                byte[] bytes = Encoding.UTF8.GetBytes(postData.ToString());
                myRequest.ContentLength = bytes.Length;

                Stream sendStream = myRequest.GetRequestStream();
                sendStream.Write(bytes, 0, bytes.Length);
                sendStream.Close();

                WebResponse myResponse = null;

                try
                {
                    myResponse = (HttpWebResponse)myRequest.GetResponse();

                }
                catch (WebException ex)
                {
                    myResponse = (HttpWebResponse)ex.Response;
                    rtn = false;
                }
                finally
                {
                    if (myResponse != null)
                    {
                        myResponse.Close();
                    }
                    myRequest.Abort();
                }
            }
            catch
            {
                rtn = false;
            }
            return rtn;
        }
        /// <summary>
        /// 转化为url传输的UTC时间格式
        /// </summary>
        /// <param name="date"></param>
        /// <returns></returns>
        private static string ToUtcTime(string date)
        {
            var rtn = string.IsNullOrEmpty(date)
                 ? DateTime.MinValue.ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'")
                 : Convert.ToDateTime(date).ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'");
            return HttpUtility.HtmlEncode(rtn);
        }

        private static string NoHtml(string htmlstring)
        {
            if (string.IsNullOrEmpty(htmlstring))
            {
                return "";
            }
            ////删除脚本   
            htmlstring = Regex.Replace(htmlstring, @"<script[^>]*?>.*?</script>", "", RegexOptions.IgnoreCase);

            htmlstring = Regex.Replace(htmlstring, @"<(.[^>]*)>", "", RegexOptions.IgnoreCase);

            htmlstring = Regex.Replace(htmlstring, @"([\r\n])[\s]+", "", RegexOptions.IgnoreCase);

            htmlstring = Regex.Replace(htmlstring, @"–>", "", RegexOptions.IgnoreCase);
            htmlstring = Regex.Replace(htmlstring, @"<!–.*", "", RegexOptions.IgnoreCase);

            htmlstring = HttpUtility.HtmlEncode(htmlstring).Trim();
            htmlstring = HttpUtility.UrlEncode(htmlstring);
            return htmlstring;
        }

        /// <summary>
        /// solr官方转义
        /// </summary>
        /// <param name="s"></param>
        /// <returns></returns>
        private static string EscapeQueryChars(string s)
        {

            var escapeCharStr = new StringBuilder();
            for (int i = 0; i < s.Length; i++)
            {

                char c = s.ToCharArray()[i];
                // These characters are part of the query syntax and must be escaped
                if (c == '\\' || c == '+' || c == '-' || c == '!' || c == '(' || c == ')' || c == ':'
                  || c == '^' || c == '[' || c == ']' || c == '\"' || c == '{' || c == '}' || c == '~'
                  || c == '*' || c == '?' || c == '|' || c == '&' || c == ';' || c == '/'
                  || Char.IsWhiteSpace(c))
                {
                    escapeCharStr.Append('\\');
                }
                escapeCharStr.Append(c);
            }
            return escapeCharStr.ToString();
        }
    }`