<template>
    <BContainer>
        <BAlert
            variant="success"
            v-model="showSaveAlert"
            dismissible
            >
            Points sauvegardés
            </BAlert>
            <BAlert
                v-model="showErrorAlert"
                variant="danger"
                dismissible
            >
            Une erreur s'est produit
            </BAlert>
        <h2 v-if="cotationInfo">
            {{ cotationInfo.title }}
        </h2>
        <h3 v-if="cotationInfo">
            Sur {{ cotationInfo.max_note }} points
        </h3>
        <BRow>
            <BCol
                id="nav-info"
                sm="2"
            >
                <div class="d-grid gap-2">
                    <BButton
                        v-if="cotationInfo"
                        :to="`/cotation/${cotationInfo.given_course}`"
                    >
                        Retour
                    </BButton>
                    <BButton
                        @click="save()"
                        variant="success"
                    >
                        Soumettre
                    </BButton>
                </div>
            </BCol>
            <BCol
                v-if="entries"
            >
                <div
                    v-for="note in entries"
                    :key="note"
                >
                    <NoteRow :note="note" />
                </div>
            </BCol>
            <BCol cols="3">
                <BTable 
                    striped
                    responsive="sm"
                    :items="studentsInCourse"
                    :fields="studentFields"
                    >
                    <template #cell(options)="data">
                        <!-- {{ op.item.student_level }} -->
                        <BButton
                        variant="success"
                        >+</BButton>
                    </template>
                    <template #cell(student)="data">
                        {{  data.item.student_level.student.first_name }}
                        {{  data.item.student_level.student.last_name }}
                        {{  data.item.student_level.classe.year }}{{  data.item.student_level.classe.letter.toUpperCase() }}
                    </template>
                    
                </BTable>
            </BCol>
        </BRow>
    </BContainer>
</template>

<script>
import axios from "axios";
import NoteRow from "./Report_NotesRow.vue";

const token = { xsrfCookieName: "csrftoken", xsrfHeaderName: "X-CSRFToken" };

export default {
    props: {
        id: {
            type: String,
            default: "0",
        },
        givencourse_id:{
            type: String,
            default: "0",
        },
    },
    components: {
        NoteRow,

    },
    data: function () {
        return {
            entries: [],
            studentsInCourse:[],
            cotationInfo: null,
            form_note: {
                id: null,
                note: null,
                comment: null,
                cotation: null,
                student_level: null,
            },
            studentFields:[
                {
                    key:'options',
                    label:'Ajouter',
                },
                {
                    key:'student',
                    label:'Élèves',
                },

                // {
                //     key:'last_name',
                //     label:'Nom',
                //     accessor: (item) => `${item.student_level.student.last_name}`,
                // },{
                //     key:'classe',
                //     label:'Classe',
                //     accessor: (item) => `${item.student_level.classe.year}${item.student_level.classe.letter.toUpperCase()}`,
                // },
            ],
            showSaveAlert: false,
            showErrorAlert: false,
        };
    },
    methods: {
        getNoteList() {
            return axios.get(`/report/api/note/?cotation=${this.id}`)
                .then((response) => {
                    if (response.data) {
                        this.entries = response.data.results;
                    }
                });
        },
        getCotationInfo() {
            return axios.get(`/report/api/cotation/${this.id}`)
                .then((response) => {
                    if (response.data) {
                        this.cotationInfo = response.data;
                    }
                });
        },
        getStudentInCourse() {
            return axios.get(`/report/api/studentlevelcourse/?course=${this.givencourse_id}`)
                .then((response) => {
                    if (response.data) {
                        console.log(response.data.results)
                        this.studentsInCourse = response.data.results;
                    }
                });
        },
        addNote(cotation_id, student_level_id) {
            this.form_note.note = -1;
            this.form_note.comment = "";
            this.form_note.cotation = cotation_id;
            this.form_note.student_level = student_level_id;
            axios.post("/report/api/note/", this.form_note, token).catch((err) => {
                console.log(err);
            });
        },
        save() {
            let countError = 0;
            this.entries.forEach((note) => {
                // console.log(note);
                this.form_note.id = note.id;
                this.form_note.note = note.note;
                this.form_note.comment = note.comment;
                this.form_note.cotation = note.cotation;
                this.form_note.student_level = note.student_level;
                
                axios.put(`/report/api/note/${this.form_note.id}/`, this.form_note, token).then(
                    () => {
                        console.log(this.form_note);
                    },
                ).catch(
                    (error) => {
                        console.log(error);
                        countError++;
                    },
                );
            });
            if (countError == 0){
                this.showSaveAlert = true;
            }else{
                this.showErrorAlert = true;
            }
            
        },
    },
    mounted: function () {
        this.getCotationInfo();
        this.getStudentInCourse();
        this.getNoteList();
    },
};

</script>
