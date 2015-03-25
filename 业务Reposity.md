  public interface IReadLogRepository : IRepository<ReadLog>
   

    public class ReadLogRepository : BaseRepository<ReadLog>, IReadLogRepository
    {
        private readonly ProjectContext _context;
        public ReadLogRepository(ProjectContext context)
            : base(context)
        {
            _context = context;
        }