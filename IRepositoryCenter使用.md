 private readonly IItemRepository _ItemRepository;
        private readonly IItemRepository_repositoryCenter;

        #endregion

        public SolrBusiness(IRepositoryCenter repositoryCenter)
        {
            _repositoryCenter = repositoryCenter;
            _iItemRepository = repositoryCenter.GetRepository<IItemRepository>();
        }


