
class BackgroundPane extends Component {

    constructor(props) {
        super(props)
        this.state = {
            imageData: ''
        }
        this.getData()
    }

    async getData() {
        const res = await axios.get('http://localhost:58282/articleBackground');
        const { data } = await res;


        console.log(data)

        this.setState({ imageData: data })
    }

    render() {
         {
            return (
                <div>
                    <img class="article-background-pane" src={this.state.imageData} />
                </div>
            );
        }
    }
}

export default BackgroundPane;