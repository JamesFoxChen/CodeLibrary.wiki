**  public interface IDemoRepository : IRepository<Demo>**
    {
        IList<Demo> GetRDemo(int id);
    }



**  public class DemoRepository : BaseRepository<Demo>, IDemoRepository**
    {
        private readonly ProjectContext _context;
        public DemoRepository (ProjectContext context)
            : base(context)
        {
            _context = context;
        }

        public IList<Demo> GetRDemo(int id)
        {
            return _context.GetRDemos.Where(p => p.Id == Id).ToList();
        }
}