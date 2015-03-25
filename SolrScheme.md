    public class SolrScheme
    {
        [SolrUniqueKey("id")]
        public string Id { get; set; }

        [SolrField("content")]
        public string Content { get; set; }

        [SolrField("title")]
        public string Title { get; set; }

        [SolrField("segment")]
        public string Segment { get; set; }

        [SolrField("boost")]
        public float Boost { get; set; }

        [SolrField("digest")]
        public string Digest { get; set; }

        [SolrField("lastModified")]
        public DateTime? LastModified { get; set; }

        [SolrField("tstamp")]
        public DateTime Tstamp { get; set; }

        [SolrField("date")]
        public DateTime Date { get; set; }

        [SolrField("contentLength")]
        public string ContentLength { get; set; }

        [SolrField("url")]
        public string Url { get; set; }

        [SolrField("_version_")]
        public long Version { get; set; }

        [SolrField("type")]
        public ICollection<string> Type { get; set; }

        [SolrField("anchor")]
        public ICollection<string> Anchor { get; set; }

        [SolrField("rss")]
        public string Rss { get; set; }

        [SolrField("isrss")]
        public string IsRss { get; set; }

        [SolrField("publishedDate")]
        public DateTime PublishedDate { get; set; }

        [SolrField("updatedDate")]
        public string UpdatedDate { get; set; }

        public string FromItem { set; get; }
        public string FromSource { set; get; }//来源网站
    }