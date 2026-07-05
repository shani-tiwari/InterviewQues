## Instead of lifecycle methods(class), use Hooks(functional) :) 

useEffect(() => {}, []) → componentDidMount
useEffect(() => {}, [dep]) → componentDidUpdate
useEffect(() => { return () => {} }, []) → componentWillUnmount
