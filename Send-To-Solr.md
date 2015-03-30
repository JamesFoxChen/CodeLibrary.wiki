  /// <summary>
        /// 将查询出来的内容添加到solr
        /// </summary>
        /// <param name="rssItems"></param>
        private void index(List<RssDTO> rssItems)
        {

            string url = ConfigHelper.GetSolrAdress();
            string dtNow = DateTime.Now.ToString("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'");
            int totalNum = rssItems.Count;
            int indexNum = 0;
            foreach (var rssItem in rssItems)
            {
                if (!SolrHelper.ExistSolrResult(rssItem.Guid))
                {
                    StringBuilder postData = new StringBuilder();
                    postData.Append("stream.body=<add><doc>");
                    postData.Append(String.Format(@"<field name=""id"">{0}</field>", NoHTML(rssItem.Guid)));

                    //id,segment,boost,digest为solr主要栏位，必须要设置，不然nutch DeDup报错，导致网页不能抓取
                    //目前已换为url作为索引
                    postData.Append(@"<field name=""segment"">20140925211654</field>");
                    postData.Append(@"<field name=""boost"">0.06995678</field>");

                    byte[] sdata = MD5.Create().ComputeHash(Encoding.UTF8.GetBytes(NoHTML(rssItem.Description)));
                    // Create a new Stringbuilder to collect the bytes
                    // and create a string.
                    StringBuilder sBuilder = new StringBuilder();

                    // Loop through each byte of the hashed data 
                    // and format each one as a hexadecimal string.
                    for (int i = 0; i < sdata.Length; i++)
                    {
                        sBuilder.Append(sdata[i].ToString("x2"));
                    }
                    postData.Append(String.Format(@"<field name=""digest"">{0}</field>", sBuilder.ToString()));
                    postData.Append(String.Format(@"<field name=""tstamp"">{0}</field>", dtNow));

                    postData.Append(String.Format(@"<field name=""url"">{0}</field>", NoHTML(rssItem.Guid)));
                    postData.Append(String.Format(@"<field name=""rss"">{0}</field>", NoHTML(rssItem.Rss)));
                    postData.Append(String.Format(@"<field name=""title"">{0}</field>", NoHTML(rssItem.Title)));
                    postData.Append(String.Format(@"<field name=""content"">{0}</field>", NoHTML(rssItem.Description)));
                    postData.Append(String.Format(@"<field name=""publishedDate"">{0}</field>", ToUTCTime(rssItem.PubDate)));
                    postData.Append(String.Format(@"<field name=""date"">{0}</field>", dtNow));
                    postData.Append(String.Format(@"<field name=""isrss"">{0}</field>", "true"));
                    postData.Append("</doc></add>&stream.contentType=text/xml;charset=utf-8&commit=true");

                    string data = postData.ToString();
                    System.Net.WebRequest myRequest = System.Net.WebRequest.Create(url);
                    myRequest.Method = "POST";
                    myRequest.Timeout = ConfigHelper.GetTimeOut();

                    myRequest.ContentType = "application/x-www-form-urlencoded";
                    byte[] bytes = Encoding.UTF8.GetBytes(data);
                    myRequest.ContentLength = bytes.Length;

                    Stream sendStream = myRequest.GetRequestStream();
                    sendStream.Write(bytes, 0, bytes.Length);
                    sendStream.Close();

                    System.Net.WebResponse myResponse = null;

                    try
                    {
                        myResponse = (HttpWebResponse)myRequest.GetResponse();
                        Console.WriteLine("index success of url :" + rssItem.Guid);
                        indexNum++;
                    }
                    catch (WebException ex)
                    {
                        myResponse = (HttpWebResponse)ex.Response;
                        Console.WriteLine("index fail of url :" + rssItem.Guid);
                        LogHelper.WriteLogRss("index fail of url :" + rssItem.Guid);
                    }
                    finally
                    {
                        if (myResponse != null)
                        {
                            myResponse.Close();
                        }
                        if (myRequest != null)
                        {
                            myRequest.Abort();
                        }
                    }
                    //StreamReader sr = new StreamReader(myResponse.GetResponseStream(), Encoding.UTF8);
                    //string strHtml = sr.ReadToEnd();
                }
            }
        }

        private string NoHTML(string Htmlstring)
        {
            ////删除脚本   
            Htmlstring = Regex.Replace(Htmlstring, @"<script[^>]*?>.*?</script>", "", RegexOptions.IgnoreCase);

            Htmlstring = Regex.Replace(Htmlstring, @"<(.[^>]*)>", "", RegexOptions.IgnoreCase);

            Htmlstring = Regex.Replace(Htmlstring, @"([\r\n])[\s]+", "", RegexOptions.IgnoreCase);

            Htmlstring = Regex.Replace(Htmlstring, @"–>", "", RegexOptions.IgnoreCase);
            Htmlstring = Regex.Replace(Htmlstring, @"<!–.*", "", RegexOptions.IgnoreCase);

            Htmlstring = HttpUtility.HtmlEncode(Htmlstring).Trim();
            Htmlstring = HttpUtility.UrlEncode(Htmlstring);
            return Htmlstring;
        }

        /// <summary>
        /// 转化为url传输的UTC时间格式
        /// </summary>
        /// <param name="date"></param>
        /// <returns></returns>
        private string ToUTCTime(string date)
        {
            string rtn = "";
            if (string.IsNullOrEmpty(date))
            {
                rtn = DateTime.MinValue.ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'");
            }
            else
            {
                rtn = Convert.ToDateTime(date).ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'");
            }
            return HttpUtility.HtmlEncode(rtn);
        }


        /// <summary>
        /// 是否为合法URL
        /// </summary>
        /// <param name="s"></param>
        /// <returns></returns>
        public static bool IsUrl(string s)
        {
            string pattern = @"^(http|https|ftp|rtsp|mms):(\/\/|\\\\)[A-Za-z0-9%\-_@]+\.[A-Za-z0-9%\-_@]+[A-Za-z0-9\.\/=\?%\-&_~`@:\+!;]*$";
            return Regex.IsMatch(s, pattern, RegexOptions.IgnoreCase);
        }

        /// <summary>  
        /// GMT时间转成本地时间  
        /// </summary>  
        /// <param name="gmt">字符串形式的GMT时间</param>  
        /// <returns></returns>  
        private DateTime GMT2Local(string gmt)
        {
            DateTime dt = DateTime.MinValue;
            try
            {
                string pattern = "";
                if (gmt.IndexOf("+0") != -1)
                {
                    gmt = gmt.Replace("GMT", "");
                    pattern = "ddd, dd MMM yyyy HH':'mm':'ss zzz";
                }
                if (gmt.ToUpper().IndexOf("GMT") != -1)
                {
                    pattern = "ddd, dd MMM yyyy HH':'mm':'ss 'GMT'";
                }

                if (pattern != "")
                {
                    dt = DateTime.ParseExact(gmt, pattern, System.Globalization.CultureInfo.InvariantCulture, System.Globalization.DateTimeStyles.AdjustToUniversal);
                    dt = dt.ToLocalTime();
                }
                else
                {
                    dt = Convert.ToDateTime(gmt);
                }
            }
            catch
            {
                try
                {
                    //GMT格式有问题,星期出现问题
                    int index = gmt.IndexOf(",");
                    if (index > 0)
                    {
                        gmt = gmt.Substring(index, gmt.Length - index);
                        DateTime.TryParse(gmt, out dt);
                    }
                    else
                    {
                        gmt = gmt.Trim();
                        index = gmt.IndexOf(" ");//如格式中无，去除第一个星期取时间
                        if (index > 0)
                        {
                            gmt = gmt.Substring(index, gmt.Length - index);
                            DateTime.TryParse(gmt, out dt);
                        }
                    }
                }
                catch { }

            }
            return dt;
        }