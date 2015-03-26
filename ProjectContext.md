 public class ProjectContext : DbContext
    {
        public ProjectContext()
            : base("DB_Name")
        {
            this.Configuration.ProxyCreationEnabled = false;
        }

        protected override void OnModelCreating(DbModelBuilder modelBuilder)
        {
            // 移除EF的表名公约
            modelBuilder.Conventions.Remove<PluralizingTableNameConvention>();
            // 移除对MetaData表的查询验证    
            modelBuilder.Conventions.Remove<IncludeMetadataConvention>();
            base.OnModelCreating(modelBuilder);
        }

        public IDbSet<DeleteLog> DeleteLogs { get; set; }
        public IDbSet<ReadLog> ReadLogs { get; set; }
    }