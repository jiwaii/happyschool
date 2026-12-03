<template>
    <BContainer>
        <BRow>
            <h2 v-if="givenCoursInfo">
                Résultats individuel:  {{ givenCoursInfo.course.short_name }} {{ givenCoursInfo.course.long_name }}
            </h2>
        </BRow>
        <BRow>
            <BCol cols="1">
                <BButton
                        v-if="givenCoursInfo"
                        :to="`/cotation/${givencourse}`"
                    >
                    Retour
            </BButton>
            </BCol>
            <BCol id="col-students" cols="4">
                <h3>Élèves</h3>
                <BTable 
                    striped
                    hover
                    :items="students"
                    :fields="studentFields"
                    @row-clicked="getStat"
                    >

                </BTable>
            </BCol>
            <BCol id="col-tab" cols="6">
                <h3 v-if="studentSelected">
                    {{ studentSelected.first_name }}
                    {{ studentSelected.last_name }}
                </h3>
                <h3 v-else>Sélectionnez un élève</h3>
                <BTable
                    striped
                    :items="notes"
                    :fields="noteCotaFields"
                    >
                </BTable>
                <!-- <BarChart /> -->
            </BCol>
        </BRow>
    </BContainer>
</template>

<script>
import axios from 'axios';
import BarChart from './Report_GivenCourse_Chart.vue';

export default {
    props: {
        givencourse:{
            type: String,
            default:"0",
        },
    },
    data: function () {
        return {
            givenCoursInfo:null,
            students: [],
            studentFields:[
                {
                    key:'first_name',
                    label:'Prénom',
                    accessor: (item) => `${item.student_level.student.first_name}`,
                },
                {
                    key:'last_name',
                    label:'Nom',
                    accessor: (item) => `${item.student_level.student.last_name}`,
                },{
                    key:'classe',
                    label:'Classe',
                    accessor: (item) => `${item.student_level.classe.year}${item.student_level.classe.letter.toUpperCase()}`,
                },
            ],
            studentSelected : "",
            notes:[],
            noteCotaFields:[
                {
                    key:'note',
                    label:'Note',
                    accessor: (item) => `${item.note}`,
                },
                {
                    key:'sur',
                    label:'Sur',
                    accessor: (item) => `${item.cotation.max_note}`,
                },
                {
                    key:'title',
                    label:'Nom',
                    accessor: (item) => `${item.cotation.title}`,
                    
                },
            ]
        };
    },
    methods: {
        loadGivenCourseInfos(){
            console.log("load givencourseinfo")
            return axios.get(`/core/api/given_course_info/${this.givencourse}`)
                .then((response) => {
                    if (response.data) {
                        // console.log(response.data)
                        this.givenCoursInfo = response.data;
                    }
                });
        },
        loadStudentInGivenCourse(){
            console.log("load student in given course")
            return axios.get(`/report/api/studentlevelcourse/?course=${this.givencourse}`)
                .then((response) => {
                    if (response.data) {
                        console.log(response.data.results)
                        this.students = response.data.results
                        // this.givenCoursInfo = response.data;
                    }
                });
        },
        getStat(event){
            // /report/api/note/?cotation=&student_level__id=2&cotation__given_course__id=4262
            console.log(event.item.student_level);
            console.log(this.givencourse)
            return axios.get(`/report/api/studentnotefromcourse/?cotation=&student_level__id=${event.item.student_level.id}&cotation__given_course__id=${this.givencourse}`)
                .then((response) => {
                    if (response.data) {
                        console.log(response.data.results);
                        // this.notes = response.data.results;
                        this.notes = response.data.results.map((item) =>{
                            item._rowVariant = (item.note < (item.cotation.max_note /2))? 'danger' : 'info' ;
                            return item;
                    });
                    this.studentSelected = event.item.student_level.student
                        // this.students = response.data.results
                        // this.givenCoursInfo = response.data;
                    }
                });
        },
    },
    components:{
        BarChart
    },
    mounted: function () {
        this.loadGivenCourseInfos();
        this.loadStudentInGivenCourse();
    },
};

</script>
