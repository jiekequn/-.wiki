
const { data, isLoading } = useQuery({
    queryKey: ['votes'],
    queryFn: async () => {
      return (await axiosInstance.get('/votes')).data;
    },
  });
1 解构赋值， 2.async await括号简写方法，3 调用方法传参时候， 换行展示更清晰


useEffect(() => {
    if (!data?.votes?.length) {
      return;
    }
    setvoteId(data.votes[0].name);
  }, [data]);
2 useEffect